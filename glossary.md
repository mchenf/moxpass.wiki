<h1 id="ao">Account, moxpass account object</h1>
A moxpass account object is an object made up with a login URL with a User Identity - User Secret pair.

It gives an URL - ID - Secret pair a friendly name to invoke different moxpass commands.

<h1 id="lu">URL, moxpass login URL</h1>
A moxpass login URL represents an endpoint where user is prompt to provide a user identity, i.e., email, phone, etc.

Usually, it is a namesake web url starting with http/https. Other formats are also accepted, descriptions like "MyNoteBookApp", or a local file url.

<h1 id="ui">Identity, ID, moxpass user identity</h1>
A moxpass user identity represents the part user is required to put in as "username" in any authentication prompt UI.

<h1 id="isp">Identity-Secret Pair</h1>
An identity-secret pair is a combination of 1:1 relationship between a <a href="#ui">moxpass user identity</a> and a <a href="#us">moxpass user secret</a>. If we are dealing with logins with sso (single sign-on), the same identity-secret pair can be reused.

<h1 id="us"> Secret, moxpass user secret</h1>
A moxpass user secret usually represents the part user is required to put in as "password" in any authentication prompt UI. Note that a moxpass user secret cannot be created without an identity. It almost always appear in an identity-secret pair.

