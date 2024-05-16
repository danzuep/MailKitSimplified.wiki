There's a few different ways of getting a MailFolder. Here are some:

1.
```cs
var mailFolderClient = new MailFolderClient(_imapReceiver);
var destinationFolder = await mailFolderClient.GetFolderAsync([mailFolderName], cancellationToken);
```

2.
```cs
public async Task<IMailFolder> GetOrCreateMailFolderAsync(string mailFolderName, CancellationToken cancellationToken = default)
{
    var client = _imapReceiver.ImapClient;
    var baseFolder = client.GetFolder(client.PersonalNamespaces[0]);
    folder = baseFolder.GetSubfolders(false, CancellationToken.None).FirstOrDefault(x =>
        mailFolderName.Equals(x.Name, StringComparison.OrdinalIgnoreCase));
    try
    {
        folder ??= await client.GetFolderAsync(mailFolderName, cancellationToken).ConfigureAwait(false);
    }
    catch (FolderNotFoundException)
    {
        folder = await baseFolder.CreateAsync(mailFolderName, isMessageFolder: true, cancellationToken);
    }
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