# Not released yet, upcoming feature for 1.0.0

Version 1.0.0 introduced the terminal page, allowing users to communicate freely with the Epic Games API through DTKAPI. The DTKAPI language offers commands for most API endpoints, helper commands, and basic programming infrastructure to streamline complex actions.

Terminal can be accessed through the "Terminal" page or by running "DesdemonaToolkitRepl.exe" directly.
## Data types

DTKAPI doesn't use conventional typing. Everything is internally a string, but specific functions achieve the behavior of other types.
```
STR.Concat("5", "6")
# "56"
MATH.Add("5", "6")
# "11"
```

## Commands
Commands have the following form and must always return a string.

```
NAMESPACE.Command[option1="value1", ...]("arg1", "arg2")
```
Options are entirely optional and non-validated arguments. All functions are free to ignore them if they are non-applicable and should work if they are not specified. This is remarkably used for freely specifying HTTP headers.

The API call to query our profile would look like this:
```
API.QueryProfile[profileId="athena"]("{}")
```
## Variables
Any result can be saved into a variable by assignment:
```
json = API.QueryProfile[profileId="athena"]("{}")
```
Variables may then be used in place of any value like this:
```
stringified = JSON.Stringify(<json>)
```

All variables are global except those used in function definitions.
### Built-in variables
- accountid - Account id of the current account.
- displayname - Display name of the current account.
- accesstoken - Access token of the current account.

## Notable commands
### PowerShell InterOp command
This language will not cover all use cases, so PowerShell InterOp is supported to add much functionality.
```
json = API.QueryProfile[profileId="athena"]("{}")
json-test-command = STR.Concat("Test-Json -Json \"", <json, "\"")
PS.Execute("json-test-command")
```
### Command definition command
```
LANG.Define[namespace="SHORTHANDS", command="ValidateJson", args="1"](json-test-command = STR.Concat("Test-Json -Json \"", <1>, "\"") | PS.Execute("json-test-command")")

```