Welcome to the ServUO-RconPacketHandlers wiki!

# Summary
This library is used to expand the remote admin capabilities of ServUO without relying on a specific library, allowing for other developers to simply handle sending/receiving UDP packets in whatever language they're most comfortable with. This is accomplished through a quasi-simplified version of the RCON implementation found in most Half-Life servers.

That said, this library is, at the moment, **very much not for beginners to programming**. Installing the scripts on your server does nothing more than let the server listen to incoming packets, as well as send outgoing packets on chat channel events. An external bot, server, or other set of code will need to be established to work with these packets and do anything meaningful, and since the library is so extremely early stages, it is not likely there will be anything useful for someone who isn't able to write their own implementation.

# Installation
Grab the Custom folder from this repo and drop it in your server's Scripts folder.

The result should look like this:

> -ServUO

> --Scripts

> ---Custom

> ----RconConfig.cfg

> ----RconPacketHandlers.cs

Check out the config file and change any settings in there that you need. The main thing you'll want to set are your RconPassword and your ListenPort. Once you've changed everything there to what you want, you can just run your server like normal. You'll see a message that says something along the lines of RCON: Listening on *.*.*.*:#### if you were successful.

## RconConfig Settings

`RconPassword=passwordgoeshere`

This setting is the password that your bot/server will use to identify itself to the server.

`ListenPort=27030`

This is the port that your ServUO server will listen for incoming packets on. Change this to whatever port you wish, as long as it isn't your ServUO server's standard port. If you require port forwarding, you will need to forward this port on your router or other device.

`ChatPacketTargetAddress=127.0.0.1`

`ChatPacketTargetPort=27035`

`ChatChannel=Discord`

These three settings pertain to your bot or server implementation. You will need to make sure they are uncommented if you want your ServUO server to relay UDP chat packets to your bot. The `ChatPacketTargetAddress` refers to the IP address of the remote bot/server that will be receiving the chat packets sent from ServUO. `ChatPacketTargetPort` refers to the port of the remote bot/server that will be receiving the chat packets sent from ServUO. `ChatChannel` refers to the channel in the server that you would like to relay chat from. This channel will be added as a static channel in the server that your players can join. As of version 0.1.3, you are able to simply enter a `*` in this value if you want to relay text from all chat channels in the server.

All three of these settings must be uncommented and set for the chat packets to send.

# Usage
Since this is an almost entirely external script, usage will be dependent upon what kind of code you write. I have included a [sample, un-tested bot](https://github.com/kuoushi/ServUO-RconPacketHandlers/tree/main/Sample%20Code) written in Python that can show you a bit of how to use this library. The bot, at its core, is a Discord bot that primarily focuses on relaying chat, with a few of the available commands implemented. I cannot offer support on this bot, but hopefully if you fill out all of the configuration JSON file appropriately, it will work for you and show you what is possible. Bare minimum, I did include a sample Python library that actually should work appropriately, and will help you to connect to the bot in your own Python code without having to use packets.

For a more detailed description of the packets, check out the [Packets](Packets) page.

# Credits
This library is written and maintained by kuoushi, however it was initially started as an updated version of the defunct [nTony Remote Admin Enrichment](https://github.com/felladrin/runuo-remote-admin-enrichment) addon that felladrin updated and shared.