# Team Leaders

Team leaders have special permissions within Alternion. They reserve their respective powers to add/remove team specific badges/sails/flags etc. This is done through adding the user to your team using the `Manage` command, or by removing them from your team using the `Remove` command.

## Contents

[Commands](#commands)
- [ListMembers](#listmembers)
- [Manage](#manage)
- [SearchUser](#searchuser)
- [ForceUpdate](#forceupdate)
- [ForceUpdateUser](#forceupdateuser)

## Commands

### ListMembers

Description:

Displays all members on your team.

Usage:

`;Alternion ListMembers`

Result:

![List Members](Images/Altlistmembers.png)

### Manage

Description:

Lets you either `add` or `remove` members from your team.

Types:
 - Remove
 - Add

UserID refers to their `Alternion ID`, individual players can get this information using the `;Alternion WhatsMyID` command. Alternativley listing the users within your team, will also display their IDs to the left of their name.

Usage:

`;Alternion Manage {Type} {UserID}`

Result:

![List Members](Images/Altadd.png)
![List Members](Images/Altremove.png)

### SearchUser

Description:

Allows you to search for users alternion ID, using either their steam or discord ID(s).

Types:
- Discord
- Steam

IDs:
- Discord ID
- Steam ID

Usage:

`;Alternion SearchUser {Type} {ID}`

Result:

![Search Discord](Images/AltSearchDiscord.png)
![Search Steam](Images/AltSearchSteam.png)

### ForceUpdate

Description:

Updates every member on the team with the provided item + ID.

Types:
- Badge
- MainSail
- Sail
- Flag

TypeID refers to the flag/badge/sail ID, these can be found on the Alternion wiki pages, they are the same as if you were to assign a skin to yourself.

Usage:

`;Alternion ForceUpdate {Type} {TypeID}`

Result:

![Force Update](Images/Altforceupdate.png)

## ForceUpdateUser

Description:

Updates the specific member on the team with the provided item + ID.

Types:
- Badge
- MainSail
- Sail
- Flag

TypeID refers to the flag/badge/sail ID, these can be found on the Alternion wiki pages, they are the same as if you were to assign a skin to yourself.

Usage:

`;Alternion ForceUpdateUser {Type} {TypeID} {AlternionID}`

Result:

![Force Update User](Altforceupdateuser.png)
