## Table of commands

* <a href="#help">!help</a>
* <a href="#downloads">!downloads</a>
* <a href="#peak">!peak</a>
* <a href="#latestplugin">!latestplugin</a>
* <a href="#plugin">!plugin</a>
* <a href="#freshplugin">!freshplugin</a>
* <a href="#topplugin">!topplugin</a>
* <a href="#commit">!commit</a>
* <a href="#classname">!classname</a>
* <a href="#question">?foo</a>
* <a href="#getphrase">!foo</a>
* <a href="#rem">!rem</a>
* <a href="#forget">!forget</a>

<a name="help"></a>
### !help

Usage: `!help`

Description: links to this page. 

Example:

    <irc_user> !help
    <Xtopherus> irc_user: https://github.com/kyrylo/xtopherus/wiki/Help

<a name="downloads"></a>
### !downloads

Usage: `!downloads`

Description: reports the number of Pry downloads. The result is cached. The cache updates every 45.000-55.000 downloads. 

Example:

    <irc_user> !downloads
    <Xtopherus> Pry was downloaded about 3,083,597 times.

<a name="peak"></a>
### !peak

Usage: `!peak`

Description: reports the peak number of users seen on the #pry channel (at Freenode).

Example:

    <irc_user> !peak
    <Xtopherus> Current peak: 53. The scorer: pry. Registered on: 2013-07-31.

<a name="latestplugin"></a>
### !latestplugin

Usage: `!latestplugin`

Description: reports the most recently updated Pry plugin.

Example:

    <irc_user> !latestplugin
    <Xtopherus> pry-debugger by Gopal Patel. I'd send a patch, but my hands doesn't work on it yet. https://github.com/nixme/pry-debugger

<a name="plugin"></a>
### !plugin

Usage: `!plugin PLUGIN_NAME`

Description: displays brief information about the PLUGIN_NAME and provides a link to its website.

Example:

    <irc_user> !plugin pry-developer_tools
    <Xtopherus> The Pry Team wrote pry-developer_tools (kisses!). A collection of developer tools for Pry users. https://github.com/pry/pry-developer_tools

<a name="freshplugin"></a>
### !freshplugin

Usage: `!freshplugin`

Description: displays the newest Pry plugin (that is, the most fresh plugin).

Example:

    <irc_user> !freshplugin
    <Xtopherus> The youngest of them is pry-hack made by marvelous Matthew Carey. https://github.com/swarley/pry-hack

<a name="topplugin"></a>
### !topplugin

Usage: `!topplugin`

Description: displays fancy plugin rating (made just for lulz). It’s also known as “Plugin of the week”.

Example:

    <irc_user> !topplugin
    <Xtopherus> No top plugin yet. I'm collecting some data, so try to wait a few days.

<a name="commit"></a>
### !commit

Usage: `!commit`

Description: displays a random commit message.

Example:

    <irc_user> !commit
    <Xtopherus> No top plugin yet. I'm collecting some data, so try to wait a few days.

<a name="classname"></a>
### !classname

Usage: `!classname`

Description: displays a random class name.

Example:

    <irc_user> !classname
    <Xtopherus> ReadableStringWriter

<a name="question"></a>
### ?foo

Usage: `?<phrase>

Description: displays descriptive information about a phrase.

Example:

    <irc_user> ?foo
    <Xtopherus> irc_user: 'foo' is 'bar' (Stored by irc_user on 2013-10-04 at 22:49:05, r0)

<a name="getphrase"></a>
### !foo

Usage: `!<foo>

Description: displays a phrase.

Example:

    <irc_user> !foo
    <Xtopherus> bar

<a name="rem"></a>
### !rem

Usage: `!rem <foo> = <bar>

Description: remembers a phrase associates with a label.

Example:

    <irc_user> !rem foo = bar
    <Xtopherus> irc_user: Thank you, sir.

<a name="forget"></a>
### !forget

Usage: `!forget <foo>

Description: removes a remembered label.

Example:

    <irc_user> !forget foo
    <Xtopherus> irc_user: Thank you, sir.