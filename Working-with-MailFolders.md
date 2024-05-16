## Getting a MailFolder

Here are a few different ways:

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
public static async Task<IMailFolder> GetOrCreateSubfolderAsync(this IMailFolder baseFolder, string mailFolderName, CancellationToken cancellationToken = default)
{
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

## Adding Mail To A Folder

```cs
await _imapReceiver.MailFolderClient.DraftsFolder.AppendAsync(mimeMessage);
```

## Moving Mail Between Folders

Here's one way:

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
