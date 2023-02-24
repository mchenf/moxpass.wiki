# moxpass-secret Manual Page
## NAME
moxpass-secret - list, generate, reveal secrets.

## SYNOPSIS
```
moxpass secret [-h | --help] 
[list <Friendly_Name]
[generate[<length> | <complexity> <length>]]
[reveal <Friendly_Name>]
[clip <Friendly_Name>]

```

***
## DESCRIPTION
This command manages <a href="./glossary#us">user secret</a> related functions: list, generate, reveal, and clip.

There are certain operations that can only be done with an authenticated login session, while others do not.

***
## OPTIONS
**-h** <br>
**--help**
> Prints the synopsis and a list of commonly used commands.

## MOXPASS-SECRET COMMANDS
**list \<Friendly_Name\>**
> Print the <a href="./glossary#lu">login URL</a> and <a href="./glossary#bc">block code</a> for a given <a href="./glossary#fn">friendly name</a>, and then prompt for login authentication.
>
> Once the login is authenticated, display secret for a certain amount of time.
>
> If the current session is already authenticated, prompt user an y/n deciding if the secret literal should be displayed. See <a href="/glossary#as">authenticated session</a>.

**generate [\<length\> | \<complexity\> \<length\>]**
> Generate a randomized <a href="./glossary#sl">secret literal</a> based on the complexity and length supplied.
>
> User must at least supply a integer number not longer than 32 to the length argument.
>
> Complexity can be lower, upper, alphabet only, no symbols, and full.

**reveal \<Friendly_Name\>**
> Try to reveal the <a href="./glossary#us">user secret</a> based on the given <a href="./glossary#fn">friendly name</a>.
>
> Will prompt for login authentication if the session is not authenticated. See <a href="/glossary#as">authenticated session</a>.

**clip \<Friendly_Name\>**
> Try to copy the <a href="./glossary#us">user secret</a> based on the given <a href="./glossary#fn">friendly name</a> to the clip board.
>
> Only works in <a href="/glossary#as">authenticated session</a>.


