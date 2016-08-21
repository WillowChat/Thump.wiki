# Getting Started

This guide assumes some basic familiarity with IRC.

Usually you'll want to put Thump on a server, so chat is synchronised across IRC and your Minecraft server. Or you can put Thump on a client, so you can talk in a channel during a single player game. If you're putting it on a client, and connecting to a multiplayer server, you should disable all events apart from messages.

Getting started is pretty straight forward - follow this guide from top to bottom and you'll be good to go!

* Install a copy of Thump from [Curse](http://minecraft.curseforge.com/mc-mods/231124-thump) in your `mods` folder
* Run Minecraft - Thump will generate default configurations at `config/thump/general.cfg` and `config/thump/services/irc.cfg`

## General configuration

You probably don't need to touch the general settings - the defaults are fine. If you do want to, in `general.cfg` you can find settings for:
* Commands
* Events (both IRC and Minecraft)
* Message formats
* Console logging

## Server configuration

A default configuration is generated for you.
* Rename `example` to something simple that identifies the network you're connecting to (the simpler the better - you'll need this ID if you want to configure the server in game)
* Add the server hostname to `S:Server` (for example, `irc.esper.net`)
* Optionally change the server's port using `I:Port`
* Optionally change the bridge's nickname (it will default to `thump-server`)
* Add a channel to the `S:Channels` list (note that Thump can connect to several channels, but you probably only want to connect to one. The hash is part of the channel name - `#mychannel` for example)
* If your channel has a channel key place an equal sign (=) between your channel name and the channel key: #mychannel=channelkey for example

**TLS is enabled by default**. See the section below if your IRC server doesn't support TLS, or you know you definitely don't want to use it. (A common error message in the log is `Unrecognised SSL message`).

The rest of the configuration options are fairly self-explanatory if you have some familiarity with IRC.

### Disabling TLS
TLS is enabled by default. If the IRC server you want to connect to doesn't support it, or you're having problems with Java and TLS, you might want to disable it.

The `tls` block in `servers.cfg` lets you do this. Set `B:UseTLS` to `false`. You usually also want to change the server port up top. Servers commonly use port `6667` for plaintext connections and `6697` for TLS connections.

## Reloading
Now you've edited your configuration files, you should restart Minecraft so they get loaded.

If you absolutely can't restart, or you're willing to live dangerously, you can do `/thump reload` in game - pay attention to the messages Thump logs and puts in your chat, though.