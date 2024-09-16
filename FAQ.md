## I don't see all my items.
The application does NOT release new version with every Fortnite update, thus only the items at the time of the release are included. But you can get new item information by fetching item data from Fortnite.GG on the Home tab (assuming Fortnite.GG already updated their website with new items).

## Item data fetch from Fortnite.GG doesn't fetch all the data.
Fortnite.GG sometimes adds a big empty gap into their item IDs for no apparent reason, which makes the application not scan enough IDs. 

~~Please, navigate to `<AppDirectory>/appsettings.json` (or open it through settings) and raise the "FortniteGgIdRange" by 2000 to 6000.~~  
In-app settings is available from version 0.2.0.

## My image export doesn't export all the items.
Only the current selection (what you can see in the Items tab) gets exported.

## I don't see some styles.
Due to technical limitations only **unlocked unlockable styles** are listed and not all may have a user-friendly name. This also applies to custom filters.

## My custom filter doesn't work.
Before submitting an issue, consult [Dtkf documentation](https://github.com/YanehCheck/DesdemonaToolkit/wiki/Custom-Filters-in-Dtkf)

## X is still not working!
[Submit an issue.](https://github.com/YanehCheck/DesdemonaToolkit/issues)