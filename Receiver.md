
## MailKitSimplified.Receiver Usage

### Installation [![NuGet](https://img.shields.io/nuget/v/MailKitSimplified.Receiver.svg)](https://nuget.org/packages/MailKitSimplified.Receiver) [![Downloads](https://img.shields.io/nuget/dt/MailKitSimplified.Receiver.svg?style=flat-square)](https://www.nuget.org/packages/MailKitSimplified.Receiver)

Package Manager Console: > `Install-Package MailKitSimplified.Receiver # -Version x.x.x`

.NET CLI Console: > `dotnet add package MailKitSimplified.Receiver # --version x.x.x`

Example:
```ps
cd ./MailKitSimplified/samples/ConsoleServiceExample
dotnet add package MailKitSimplified.Receiver --version 2.4.8-tags-v2-4-8-eta0001
../MailKitSimplified.ConsoleServiceExample.sln
```

### Setup

If you're not familiar with dependency injection then you can specify the IMAP host address like this:

```csharp
using var imapReceiver = ImapReceiver.Create("imap.example.com:993")
    .SetCredential("user@example.com", "App1icati0nP455w0rd")
    .SetProtocolLog("Logs/ImapClient.txt")
    .SetFolder("INBOX/My Subfolder");
```

An email receiver must have a IMAP host address and a network credential, leaving out the port number will normally choose the right port automatically (e.g. 143 or 993). Use SetProtocolLog("console") to quickly debug with detailed logging to the console.

### Receiving Mail

To download full emails with attachments and everything: 

```csharp
var mimeMessages = await imapReceiver.ReadMail
    .Skip(0).Take(250, continuous: true)
    .GetMimeMessagesAsync();
```

The Skip() and Take() methods are optional, but they allow you to specify a range of message instead of potentially downloading thousands of emails, something that could take a very long time. You should always use a CancellationToken, especially if you don't set Take to a small number.

To just download the email parts you want to use (UniqueId is very fast so all results are returned):

```csharp
var messageSummaries = await imapReceiver.ReadFrom("INBOX")
    .GetMessageSummariesAsync(MessageSummaryItems.UniqueId);
```

To query the SMTP server and get unique IDs for the top 250 emails:

```csharp
var messageSummaries = await imapReceiver.ReadMail.Query(SearchQuery.All)
    .GetMessageSummariesAsync(MailFolderReader.CoreMessageItems);
```

Other useful [MessageSummaryItems](http://www.mimekit.net/docs/html/T_MailKit_MessageSummaryItems.htm) to know about are Size, InternalDate, Envelope, and BodyStructure.

Further examples (how to set up MailKit IMAP server logs etc.) can be found in the [samples](https://github.com/danzuep/MailKitSimplified/tree/main/samples) and [tests](https://github.com/danzuep/MailKitSimplified/tree/main/tests/MailKitSimplified.Receiver.Tests) folders on [GitHub](https://github.com/danzuep/MailKitSimplified).

### Dependency Injection

[Dependency Injection](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-usage#register-services-for-di) is recommended over manual setup as the built-in garbage collector will handle lifetime and disposal.

```csharp
using MailKitSimplified.Receiver;

IHost host = Host.CreateDefaultBuilder(args)
    .ConfigureServices((context, services) =>
    {
        services.AddHostedService<ExampleNamespace.EmailService>();
        services.AddMailKitSimplifiedEmailReceiver(context.Configuration);
    })
    .Build();

await host.RunAsync();
```

You could choose to configure the services manually, but I think appsettings.json is better:

```csharp
services.AddEmailReceiverOptions(o => { o.ImapHost = "localhost"; o.ImapPort = 143; });
services.AddFolderMonitorOptions(o => { o.IdleMinutes = 9; });
```

Add the following in appsettings.json (check Properties -> Copy to Output Directory -> Copy if newer):

```json
{
  "EmailReceiver": {
    "MailFolderName": "INBOX",
    "ImapHost": "imap.example.com",
    "ImapPort": 993,
    "ImapCredential": {
      "UserName": "user@example.com",
      "Password": "App1icati0nP455w0rd"
    },
    "ProtocolLog": "Logs\\ImapClient.txt"
  },
  "FolderMonitor": {
    "IgnoreExistingMailOnConnect": false,
    "MessageSummaryItems": "None",
    "IdleMinutes": 9,
    "MaxRetries": 3
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "MailKitSimplified.Receiver.Services.MailKitProtocolLogger": "Debug"
    }
  }
}
```

Now you can use the fully configured IImapReceiver, IMailFolderReader, or IMailReader anywhere you want with no other setup! For example:

```csharp
public class EmailService
{
    private readonly IMailFolderReader _readMail;

    public EmailService(IMailFolderReader readMail) {
        _readMail = readMail;
    }
}
```

That's how receiving emails can become as simple as one line of code.

```csharp
var mimeMessages = await _readMail.Take(10).GetMimeMessagesAsync();
```

### Mail Folder Idle Monitor

To asynchronously monitor the mail folder for incoming messages:

```csharp
await new MailFolderMonitor(imapReceiver).SetMessageSummaryItems(MessageSummaryItems.Envelope)
    .SetIgnoreExistingMailOnConnect(true).SetIdleMinutes(29).SetMaxRetries(1)
    .OnMessageArrival((messageSummary) => OnArrivalAsync(messageSummary))
    .OnMessageDeparture((messageSummary) => OnDepartureAsync(messageSummary))
    .IdleAsync();
```

The values shown above are the default method override values, the de-factro FolderMonitorOptions are UniqueId, false, 9, and 3 respectively. If you're happy with the latter then using MailFolderMonitor is even easier:

```csharp
await imapReceiver.MonitorFolder.OnMessageArrival(ForwardMessageAsync).IdleAsync();
```

One line of code instead of [251](https://github.com/jstedfast/MailKit/blob/master/Documentation/Examples/ImapIdleExample.cs)! It never used to be that easy.

### Message Flags

[Here's how to mark all incoming messages as Seen](https://github.com/jstedfast/MailKit#setting-message-flags-in-imap):
```csharp
await imapReceiver.MonitorFolder
	.OnMessageArrival(m => m.AddFlagsAsync(MessageFlags.Seen))
	.IdleAsync(); //cancellationToken
```
Adding flags to a message summary now also checks to make sure the folder is open and writeable.

[Here's how to delete the first 250 Seen messages in the Inbox](https://github.com/jstedfast/MailKit#deleting-messages-in-imap) ([v2.5.1-alpha / RC1](https://www.nuget.org/packages/MailKitSimplified.Receiver/2.5.1-tags-v2-5-1-alp-0001)):
```csharp
var messageSummaries = await imapReceiver.ReadMail.Query(SearchQuery.Seen).GetMessageSummariesAsync();
await imapReceiver.MailFolderClient.DeleteMessagesAsync(messageSummaries); //cancellationToken
```
If there's a delete flag then it calls the Expunge method internally.

### Forwarding Emails

Here's how to forward an email:

```csharp
async Task ForwardMessageAsync(IMessageSummary messageSummary)
{
    var mimeForward = await messageSummary.GetForwardMessageAsync(
        "<p>FYI.</p>", includeMessageId: true);
    mimeForward.From.Add("from@example.com");
    mimeForward.To.Add("to@example.com");
    _logger.LogInformation($"Reply: \r\n{mimeForward.HtmlBody}");
    await _smtpSender.SendAsync(mimeForward); //cancellationToken
}
```

### Replying To Emails

Here's how to download an email and reply to it:

```csharp
var mimeMessages = await _imapReceiver.ReadMail.Take(1).GetMimeMessagesAsync();
var mimeReply = mimeMessages.Single().GetReplyMessage("<p>Reply here.</p>", addRecipients: true);
```

To only download the email parts you want to use:

```csharp
var messageSummaries = await imapReceiver.ReadMail.Take(1)
    .GetMessageSummariesAsync(MessageSummaryItems.All);
var mimeReply = await messageSummaries.Single()
    .GetReplyMessageAsync("<p>Reply here.</p>");
mimeReply.From.Add(new MailboxAddress("", "from@localhost"));
mimeReply.To.Add(new MailboxAddress("", "to@localhost"));
```

One line of code instead of [238](https://github.com/jstedfast/MimeKit/blob/master/FAQ.md#q-how-do-i-reply-to-a-message)! It never used to be that easy.

### Download MimeMessage

You can easily save any email and use it again later as a template.

```cs
var mimeMessage = await messageSummary.GetMimeMessageAsync(cancellationToken);
string downloadFilePath = Path.GetFullPath(filePath);
await MimeMessageReader.Create(mimeMessage).SetLogger(_loggerFactory)
    .SaveAsync(downloadFilePath, false, cancellationToken);
```

### See Also
 * [MailKitSimplified wiki homepage](https://github.com/danzuep/MailKitSimplified/wiki/Home)
 * [MailKitSimplified.Sender wiki](https://github.com/danzuep/MailKitSimplified/wiki/Sender)
 * [IMAP test environment](https://github.com/rnwood/smtp4dev)
