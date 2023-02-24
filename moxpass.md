# moxpass Manual Page
## NAME
moxpass - mo's secrets & passwords manager

## SYNOPSIS
```
moxpass [-v | --version] [-h | --help]
<command> [<args>]
```


***

## DESCRIPTION
Moxpass is a secrets & passwords manager. It is a console application written with C#.

User can use Moxpass to help manage, remember, display, and generate secrets and passwords.

***

## OPTIONS
**-v** <br>
**--version**
> Prints the current Moxpass version.

**-h** <br>
**--help**
> Prints the synopsis and a list of commonly used commands.

## MOXPASS COMMANDS
<a href="./moxpass-account">moxpass-account</a>

> Operations related to a moxpass account object, such as list, add, add url, or add id, etc.


<a href="./moxpass-secret">moxpass-secret</a>

> Operations related to user secrets, such as, reveal, generate, clip.


moxpass-login

> Operations related to authenticating a moxpass login.


moxpass-config

> Operations related to getting and setting the moxpass configurations.


moxpass-complete

> **[Internal Use]** This command helps the PowerShell console to provide tab auto-completion features.




