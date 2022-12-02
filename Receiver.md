
## MailKitSimplified.Receiver Usage

### Installation [![NuGet](https://img.shields.io/nuget/v/MailKitSimplified.Receiver.svg)](https://nuget.org/packages/MailKitSimplified.Receiver) [![Downloads](https://img.shields.io/nuget/dt/MailKitSimplified.Receiver.svg?style=flat-square)](https://www.nuget.org/packages/MailKitSimplified.Receiver)

NuGet: > `Install-Package MailKitSimplified.Receiver # -Version x.x.x`

.NET CLI: > `dotnet add package MailKitSimplified.Receiver # --version x.x.x`

### Setup

If you're not familiar with dependency injection then you can specify the IMAP host address like this:

```csharp
using var imapReceiver = ImapReceiver.Create("imap.example.com:993")
    .SetCredential("U5ern@m3", "P455w0rd")
    .SetProtocolLog("Logs/ImapClient.txt")
    .SetFolder("INBOX/Subfolder");
```

An email receiver must have a IMAP host address, a network credential (unless you're using something like [smtp4dev](https://github.com/rnwood/smtp4dev)), and sometimes a port number, but leaving the port as the default value of 0 will normally choose the right port automatically (e.g. 143, 993). Use SetProtocolLog("") to quickly debug with detailed logging to the console, or use something like SetProtocolLog("Logs/ImapClient.txt") to output logs to a file.

### Receiving Mail

To download full emails with attachments and everything: 

```csharp
var mimeMessages = await imapReceiver.ReadMail
    .Skip(0).Take(10, continuous: true).GetMimeMessagesAsync();
```

The Take() method overrides the default limit of 250 results.

To just download the email parts you want to use:

```csharp
var messageSummaries = await imapReceiver.ReadFrom("INBOX/My Subfolder")
    .GetMessageSummariesAsync(MessageSummaryItems.UniqueId);
```

Other useful [MessageSummaryItems](http://www.mimekit.net/docs/html/T_MailKit_MessageSummaryItems.htm) to know about are Size, InternalDate, Envelope, and BodyStructure.

Further examples (how to set up MailKit IMAP server logs etc.) can be found in the [samples](https://github.com/danzuep/MailKitSimplified/tree/main/samples) and [tests](https://github.com/danzuep/MailKitSimplified/tree/main/tests/MailKitSimplified.Receiver.Tests) folders on [GitHub](https://github.com/danzuep/MailKitSimplified).

### MailKitSimplified.Receiver Dependency Injection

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
services.AddEmailReceiverOptions(o => { o.ImapHost = "localhost"; o.ImapPort = 25; });
services.AddFolderMonitorOptions(o => { o.IdleMinutes = 9; });
```

Add the following in appsettings.json (check Properties -> Copy to Output Directory -> Copy if newer):

```json
{
  "EmailReceiver": {
    "MailFolderName": "INBOX",
    "ImapHost": "localhost",
    "ImapPort": 143,
    "ImapCredential": {
      "UserName": "",
      "Password": ""
    },
    "ProtocolLog": "Logs\\ImapClient.txt"
  },
}
```

Now you can use the fully configured IImapReceiver or IMailReader anywhere you want with no other setup! For example:

```csharp
public class EmailService
{
    private readonly IMailReader _readEmail;

    public EmailService(IMailReader readEmail) {
        _readEmail = readEmail;
    }
}
```

That's how receiving emails can become as simple as one line of code.

```csharp
var mimeMessages = await _readEmail.Skip(0).Take(10).GetMimeMessagesAsync();
```

### Mail Folder Idle Monitor

To asynchronously monitor the mail folder for incoming messages (Set method values shown are the defaults for each method):

```csharp
await new MailFolderMonitor(imapReceiver).SetMessageSummaryParts(MessageSummaryItems.Envelope)
    .SetProcessMailOnConnect(true).SetIdleMinutes(29).SetMaxRetries(1)
    .OnMessageArrival((messageSummary) => OnArrivalAsync(messageSummary))
    .OnMessageDeparture((messageSummary) => OnDepartureAsync(messageSummary))
    .IdleAsync();
```

It never used to be that easy, you're welcome 🥲.

### See Also
 * [MailKitSimplified wiki homepage](https://github.com/danzuep/MailKitSimplified/wiki/Home)
 * [MailKitSimplified.Sender wiki](https://github.com/danzuep/MailKitSimplified/wiki/Sender)
