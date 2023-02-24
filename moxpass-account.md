# moxpass-account Manual Page
## NAME
moxpass-account - Manage a moxpass account object

## SYNOPSIS
```
moxpass account [-h | --help] 
                [list [-a | --all | <Friendly_Name> | <Login_Url>]] 
                [add <Friendly_Name> [<Login_Url>] [<User_Identity>]] 
                [<Friendly_Name> url-add <Login_Url>]
                [<Friendly_Name> url-del <Login_Url>]
                [<Friendly_Name> id-add <User_Identity>]
                [<Friendly_Name> id-del <User_Identity>]
```

***
## DESCRIPTION
This command manages a moxpass account object which is specified by a moxpass login session.

There are certain operations that can only be done with an authenticated login session, while others do not.

***
## OPTIONS
**-h** <br>
**--help**
> Prints the synopsis and a list of commonly used commands.

## MOXPASS-ACCOUNT COMMANDS
**list**
> Print current moxpass account object details based on the arguments provided. Can print every object, or try to print a specific account object based on a friendly name, or a login URL.<br>
> *[No Authenticated Login Required]*

**add**
> Create a new moxpass account object based on the arguments provided. Both login URL and User Identity are optional.

**<Friendly_Name> url-add <Login_Url>**
> Add a Login URL to a moxpass account object. It doesn't have to be an URL that works. If it doesn't work, moxpass will prompt the user asking if this is a mistake or something expected. A common usage is to add a name of an application as the login URL.

**<Friendly_Name> url-del <Login_Url>**
> Delete a Login URL from a moxpass account object. It must be something that already exists.

**<Friendly_Name> id-add <User_Identity>**
> Add a user identity to a moxpass account object.

**<Friendly_Name> id-del <User_Identity>**
> Delete a user identity from a moxpass account object. It must be something that already exists.



