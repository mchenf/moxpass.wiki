# moxpass-account Manual Page
## NAME
moxpass-account - Manage a <a href="./glossary#ao">moxpass account object</a>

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
This command manages a <a href="./glossary#ao">moxpass account object</a> under a specified moxpass login session.

There are certain operations that can only be done with an authenticated login session, while others do not.

***
## OPTIONS
**-h** <br>
**--help**
> Prints the synopsis and a list of commonly used commands.

## MOXPASS-ACCOUNT COMMANDS
**list**
> Print current <a href="./glossary#ao">moxpass account object</a> details based on the arguments provided. Can print every object, or try to print a specific account object based on a friendly name, or a login URL.<br>
> *[No Authenticated Login Required]*

**add**
> Create a new <a href="./glossary#ao">moxpass account object</a> based on the arguments provided. Both login URL and User Identity are optional.

**<Friendly_Name> url-add <Login_Url>**
> Add a <a href="./glossary#lu">Login URL</a> to a <a href="./glossary#ao">moxpass account object</a>. 
> 
> It doesn't have to be an URL that works. If url doesn't work, moxpass will prompt the user asking if this is a mistake or intended. A common usage is to add a name of an application as the login URL.

**<Friendly_Name> url-del <Login_Url>**
> Delete a <a href="./glossary#lu">Login URL</a> from a <a href="./glossary#ao">moxpass account object</a>. It must be something that already exists.

**<Friendly_Name> id-add <User_Identity>**
> Add a <a href="./glossary#ui">user identity</a> to a <a href="./glossary#ao">moxpass account object</a>.

**<Friendly_Name> id-del <User_Identity>**
> Delete a <a href="./glossary#ui">user identity</a> from a <a href="./glossary#ao">moxpass account object</a>. It must be something that already exists.



