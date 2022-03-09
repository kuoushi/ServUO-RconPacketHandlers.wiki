This page describes the packet format used in this library.

# RCON Packets and Commands

Basic packet structure for commands sent to the ServUO server (spaces only added for visual clarity here):

`0xFF FF FF FF 1C (challenge) (password) (parameters) 0A`

Header: int 32, -1, 4 bytes of 0xFF

Command: 0x1C (command identifier byte)

Challenge: 8 random bytes the server uses to identify and verify commands.

Password: Password given to authenticate users.

Parameters: Anything else the command requires. Integers are 4 bytes. Booleans are 1 byte. Strings are an arbitrary number of bytes followed by a null byte (0x00)

Footer: 0x0A (Closing byte to help verify packets)

## GetChallenge

`0x1A`

Ex: `0xFF FF FF FF 1A 0A`

Send this command with no following parameters to request a challenge code from the server. The server will respond with a packet containing a series of random bytes that you will need to save, then use in all of the following commands. I recommend you get a fresh challenge code every time you send any command, but it isn't necessary just yet.

Server will send a packet like the following as a response:

`0xFF FF FF FF 0A 20 11 22 33 44 55 66 77 88 20 32 0A`

Header > Success byte > Delimiter > 8-byte challenge code > Delimiter > Success > Footer

## Status

`0x1B`

Ex: `0xFF FF FF FF 1B (challenge) (password) 00 0A`

Send this command with a challenge and the password to request server status information. The response packet will look like the following:

Ex: `0xFF FF FF FF 0A (shard name) 00 (online player count - int 32) (total character count - int 32) (total account count - int 32) (total item count - int 32) 0A`

## Broadcast

`0x1C`

Ex: `0xFF FF FF FF 1C (challenge) (password) 00 (message) 00 (hue - int 32) (access level - int 32) 0A`

Send this command with a challenge, the password, and your desired message to broadcast a message to the whole server. You will also need to include a 4-byte integer to specify a hue, and an access level (0 - 10). The access level lets you choose who you want to be able to see the broadcast. If you want players and up, it is 0. If you want staff and up, it is 2, etc.

## Channel Send

`0x1D`

Ex: `0xFF FF FF FF 1D (challenge) (password) 00 (channel) 00 (message) 00 (hue - int 32) 0A`

Send this command with a challenge, the password, your desired channel, and a message to send a message to a specific chat channel in the server. You will also need to include a 4-byte integer to specify a hue.

## Save

`0x1E`

Ex: `0xFF FF FF FF 1E (challenge) (password) 00 0A`

Send this command with a challenge and the password to start a server save.

## Shutdown/Restart

`0x1F`

Ex: `0xFF FF FF FF 1F (challenge) (password) 00 (save bool) (restart bool) 0A`

Send this command with a challenge, the password, and then two 1-byte bools to specify whether or not the server should save and/or restart.

## KeepAlive

`0x20`

Ex: `0xFF FF FF FF 20 0A`

This command is used to refresh the last time a packet was sent from the given address. It isn't used currently, but in the coming versions challenges will be flushed unless they are kept alive. Sending other commands with a challenge also refreshes the challenge code's usage.

## Verify Ownership to External Source

`0x21`

Ex: `0xFF FF FF FF 21 (challenge) (password) (code: int32) (account to link) 0a`

This command is used to allow the remote bot/server to confirm ownership of an in-game account. The ServUO server will send a message to the specified account with the given integer challenge code in-game if a character on that account is online. Then, the player will use a command in-game using the given challenge code to confirm that they did ask for their account to be linked. The ServUO server will then finally send a packet containing the character's name and code to the remote server so that the remote server can confirm the link. Since this packet relies on user input, the initial response packet will only contain a success or failure byte. The packet containing the confirmation challenge code and account name will only be sent after the player types the given command.

An example confirmation response packet (a byte-encoded string).

Ex: `UO(tab)v(tab)account name(tab)code`

## Kick/Ban a Mobile/Account

`0x22`

Ex: `0xFF FF FF FF 22 (challenge) (password) (ban: 1-byte boolean) (kick: 1-byte boolean) (is account: 1-byte boolean) (mobile/account name) 00 0a`

The `ban` and `kick` boolean bytes tell the server what you want to do. If `kick` is True and Ban is false, the user will simply be kicked. If both are True, the user will be kicked and banned. Etc. The `is account` boolean byte tells the server if the name being sent is an account or a mobile/character name. If the byte is True, then the name is an account name. If it is False, then the name is a character name.

## Unban an Account

`0x23`

Ex: `0xFF FF FF FF 23 (challenge) (password) (account name) 00 0a`

This will unban the account specified. Nothing special. It will only take account names.

## Online User List

`0x24`

Ex: `0xFF FF FF FF 24 (challenge) (password) (start index: int 32) (page size: int 32) 00 0a`

This will return a packet containing a list of `page size` users, starting at `start index` and running until it hits the end of the list or the specified number of elements in page-size. If you pass `-1` to `page size`, it will attempt to return a list of all users. Not recommended for larger servers, and could actually break the script. Haven't been able to test much of the larger counts yet.

## Add Log Packet Target

`0x25`

Ex: `0xFF FF FF FF 24 (challenge) (password) (ip address: string) (port: int 32) 00 0a`

This will add a new target address for the server to send log packets to. Generally, you won't need this if you're using the config file to set your log targets, but it allows you to add one while the server is still running if necessary.

## Remove Log Packet Target

`0x26`

Ex: `0xFF FF FF FF 24 (challenge) (password) (ip address: string) (port: int 32) 00 0a`

This will remove a target address from the server's list of addresses to send log packets to. Generally, you won't need this if you're using the config file to set your log targets, but it allows you to remove one while the server is still running if necessary.

# Log Packets

Logs sent from the ServUO server to a target will take the following format.

`UO(tab)event type(tab)account name(tab)mobile serial(tab)mobile name(tab)region name(tab)coordinates(tab)ip address(tab)target mobile serial(tab)target mobile name(tab)message/extra`

Think of it like a table with 11 columns. Every log packet will contain these 11 columns, but not all of them will have information in them since some of the events don't come with said information. (A `Shutdown` event, for instance, doesn't have any related account name since it's a System event.) Generally, any extra information can be found in the last column (such as with any chat channel or world chat messages, this last column will contain the text of the message itself).

The only vague exception to the rule is with Chat events. The event type will be named `Chat.ChannelName`. So, if you have players chatting in the `General` channel, then `Chat.General` will be the event type.

## List of Events
The following list contains every event that the script is able to send to a given target address.
* Speech
* Login
* Logout
* Connected
* Disconnected
* Shutdown
* PlayerMurdered
* PlayerDeath
* OnKilledBy
* OnEnterRegion
* CreateGuild
* JoinGuild
* CharacterCreated
* Crashed
* HelpRequest
* RenameRequest
* DeleteRequest
* QuestComplete
* AccountLogin
* GameLogin
* ClientTypeReceived
* ClientVersionReceived
* Chat Channel Message

