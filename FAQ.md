## My image export doesn't export all the items.
Only the current selection (what you can see in the Items tab) gets exported.

## Item data fetch from Fortnite.GG doesn't fetch all the data.
Fortnite.GG sometimes adds a big empty gap into their item IDs for no apparent reason, which makes the application not scan enough IDs. Please, navigate to `<AppDirectory>/appsettings.json` (or open it through settings) and raise the "FortniteGgIdRange" by 2000 to 6000.

## My custom filter doesn't work.
Before submitting an issue, consult [Dtkf documentation](#Custom-filters)

## X is still not working!
[Submit an issue.](https://github.com/YanehCheck/DesdemonaToolkit/issues)