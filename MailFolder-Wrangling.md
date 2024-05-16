There's a few different ways of getting a MailFolder. Here are some:

1.
```cs
var mailFolderClient = new MailFolderClient(_imapReceiver);
var destinationFolder = await mailFolderClient.GetFolderAsync([mailFolderName], cancellationToken);
```

2.
```cs
public async Task<IMailFolder> GetOrCreateMailFolderAsync(string mailFolderName, IMailFolder? baseFolder = null, CancellationToken cancellationToken = default)
{
    if (baseFolder == null)
        baseFolder = _imapReceiver.ImapClient.Inbox;
    IMailFolder mailFolder;
    try
    {
        mailFolder = await baseFolder.GetSubfolderAsync(mailFolderName, cancellationToken);
    }
    catch (FolderNotFoundException)
    {
        mailFolder = await baseFolder.CreateAsync(mailFolderName, isMessageFolder: true, cancellationToken);
    }
    return mailFolder;
}
```

3.
```cs
private async Task MoveToDestinationAsync(IMessageSummary messageSummary, string destinationFolderName, CancellationToken cancellationToken = default)
{
    IMailFolder destinationFolder;

    try
    {
        destinationFolder = await messageSummary.Folder.GetSubfolderAsync(destinationFolderName, cancellationToken);
    }
    catch (FolderNotFoundException)
    {
        destinationFolder = await messageSummary.Folder.CreateAsync(destinationFolderName, isMessageFolder: true, cancellationToken);
    }

    await messageSummary.MoveToAsync(destinationFolder, cancellationToken);
}
```

4.
`await _imapReceiver.MailFolderClient.DraftsFolder.AppendAsync(mimeMessage);`