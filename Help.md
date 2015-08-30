## Table of commands

* <a href="#help">!help</a>
* <a href="#downloads">!downloads</a>
* <a href="#seen">!seen</a>
* <a href="#memo">!memo</a>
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
* <a href="#find">!find</a>
* <a href="#give">!give</a>
* <a href="#msg">!msg</a>
* <a href="#alias">!alias</a>
* <a href="#possess">!possess</a>
* <a href="#revoke">!revoke</a>
* <a href="#protolol">!protolol</a>
* <a href="#tw">!tw</a>
* <a href="#seen">!seen</a>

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

<a name="seen"></a>
### !seen

Usage: `!seen <username>`

Description: check when the last time the bot saw this user.

Example:

    <irc_user> !seen some_user
    <Xtopherus> irc_user: I've never seen some_user before, sorry!

<a name="memo"></a>
### !memo

Usage: `!memo for <username>: <message>`, `!memo <username> <message>`

Description: makes remember a notice for &lt;username&gt;. When &lt;username&gt;
joins the channel, posts &lt;message&gt;. If &lt;username&gt; doesn’t join for a
long time, the memo will be discarded. Supports private memos.

Example:

    <irc_user> !memo for some_user: hello, hi!
    <irc_user> /msg memo for some_user: hello, hi!
    <irc_user> !memo some_user hello,hi!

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

Usage: `!plugin <pugin_name>`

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

Usage: `?<phrase>`

Description: displays descriptive information about a phrase. Accepts an arbitrary version prefix.

Example:

    <irc_user> ?foo
    <Xtopherus> irc_user: 'foo' is 'bar' (Stored by irc_user on 2013-10-04 at 22:49:05, r0)

<a name="getphrase"></a>
### !foo

Usage: `!<foo>`

Description: displays a phrase. Accepts an arbitrary version prefix.

Example:

    <irc_user> !foo
    <Xtopherus> bar

Example (with prefix):

    <irc_user>  !rem foo = foo1
    <Xtopherus> irc_user: Thank you, sir.
    <irc_user>  !rem foo = foo2
    <Xtopherus> irc_user: Thank you, sir.
    <irc_user>  0!foo
    <Xtopherus> irc_user: foo1

<a name="rem"></a>
### !rem

Usage: `!rem <foo> = <bar>`

Description: remembers a phrase associates with a label.

Example:

    <irc_user> !rem foo = bar
    <Xtopherus> irc_user: Thank you, sir.

<a name="forget"></a>
### !forget

Usage: `!forget <foo>`

Description: removes a remembered label. Accepts an arbitrary version prefix.

Example:

    <irc_user> !forget foo
    <Xtopherus> irc_user: Thank you, sir.

<a name="find"></a>
### !find

Usage: `!find <foo>`

Description: finds occurrences of foo in the database.

Example:

    <irc_user> !find foo
    <Xtopherus> irc_user: Matches for foo: foo1[0], foo2[0], foo3[0], foo[0]

<a name="give"></a>
### !give

Usage: `!give <irc_user> <rem>`

Description: sends a rem directly to the IRC user. Accepts an arbitrary version prefix.

Example:

    <irc_user> !give foouser foo
    <Xtopherus> foouser: bar

<a name="msg"></a>
### !msg

Usage: `!msg <irc_user> <rem>`

Description: sends a private message with a rem directly to the IRC user. Accepts an arbitrary version prefix.

Example:

    <irc_user> !msg irc_user foo
    *pm* <Xtopherus> bar

<a name="alias"></a>
### !alias

Usage: `!alias <foo> => <baz>`

Description: aliases foo to baz

Example:

    <irc_user> !alias foo => baz
    <Xtopherus> irc_user: Thank you, sir.

<a name="possess"></a>
### !possess

Usage: `!possess`

Description: you must write this command as a private message to the bot. Possesses the bot, so you can write messages on behalf of it. 

Example:

    <irc_user> !possess
    <Xtopherus> Oh, hello! I'm under your control for 300 seconds. Now, write something! Prefix your sentence with an exclamation mark.
    <irc_user> !Hello, guys.

Xtopherus will post "Hello, guys." on the main channel.

After some time Xtopherus will recover:

    <Xtopherus> What happened? I was unconcious! You used me like a tool! I'm not your marionette. Farewell!

<a name="revoke"></a>
### !revoke

Usage: `!possess`

Description: you must write this command as a private message to the bot. Revokes the possessed bot early.

Example:

    <irc_user> !revoke
    <Xtopherus> What happened? I was unconcious! You used me like a tool! I'm not your marionette. Farewell!

<a name="protolol"></a>
### !protolol

Usage: `!protolol`

Description: posts a protolol joke.

Example:

    <irc_user> !protolol
    <Xtopherus> @Lasibian The great thing about HTTP 300 jokes is that you get at least one. #protolol

<a name="tw"></a>
### !tw

Usage: `!tw`

Description: search Twitter. Displays 3 recent tweets. Excludes retweets. You can also use hashtags.

Example:

    <irc_user> !tw ruby
    <Xtopherus> @kaybearrz: But I really do hate ruby ..   #bitchrabbit
    <Xtopherus> @plaxton_ruby: Okay actually Byebye
    <Xtopherus> @Robb_Comer: Her nose starts to bleed, the most beautiful ruby red

<a name="seen"></a>
### !seen

Usage: `!seen <username>`

Description: allows users to ask the bot when the last time it saw a given user. Implemented by https://github.com/bhaberer/cinch-seen

Example:

    <irc_user> !seen other_irc_user  
    <Xtopherus> irc_user: I last saw other_irc_user 32 seconds ago saying 'bye-bye'
  