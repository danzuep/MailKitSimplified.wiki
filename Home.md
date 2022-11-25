# MailKitSimplified

Sending and receiving emails sounds simple, after all, electronic mail existed [decades](https://en.wikipedia.org/wiki/History_of_email) before the [Internet](https://en.wikipedia.org/wiki/History_of_the_Internet). If you're looking for an all-in-one .NET solution for email, you'll quickly discover [MailKit](https://github.com/jstedfast/MailKit) is recommended by even the likes of [Microsoft](https://learn.microsoft.com/en-us/dotnet/api/system.net.mail.smtpclient?view=net-6.0#remarks) due to how it implements the [RFC standard](https://www.rfc-editor.org/rfc/rfc2822). Unfortunately the downside of doing it all is that MailKit can be difficult to [set up](https://github.com/jstedfast/MailKit#using-mailkit) [and use](https://github.com/jstedfast/MimeKit/blob/master/FAQ.md#messages-1), especially the first time you go to try something like [working with attachments](https://github.com/jstedfast/MimeKit/blob/master/FAQ.md#q-how-do-i-tell-if-a-message-has-attachments) or [writing a reply](https://github.com/jstedfast/MimeKit/blob/master/FAQ.md#q-how-do-i-reply-to-a-message). The aim of this package is to make sending and receiving emails as simple as possible!

## SMTP with MailKitSimplified.Sender

Sending an email is now as easy as:

```csharp
using var smtpSender = SmtpSender.Create("localhost")
await smtpSender.WriteEmail.To("test@localhost").SendAsync();
```

## IMAP with MailKitSimplified.Receiver

Receiving emails is now as easy as:

```csharp
using var imapReceiver = ImapReceiver.Create("imap.example.com")
var mimeMessages = await imapReceiver.ReadFrom("INBOX").GetMimeMessagesAsync();
```

## Example Usage

Examples of more advanced features like a hosted service or an ASP.NET API can be found in the [GitHub](https://github.com/danzuep/MailKitSimplified) [samples](https://github.com/danzuep/MailKitSimplified/tree/main/samples).
 * [MailKitSimplified.Sender wiki](https://github.com/danzuep/MailKitSimplified/wiki/Sender)
 * [MailKitSimplified.Receiver wiki](https://github.com/danzuep/MailKitSimplified/wiki/Receiver)
