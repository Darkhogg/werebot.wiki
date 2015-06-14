> **Note**: This document contains specific information about [Rizon][], the network used for the official *Werebot*.  Other networks work similarly, but may require different configuration settings.

IRC Clients
-----------

In order to enter any IRC network, you need to use an IRC client.  In this how-to guide, we're going to focus only on two:  Rizon's own [qChat](#qChat-Web) web client and the [HexChat](#HexChat-Desktop) desktop client.


### qChat (Web)

**qChat** is a web client based on the [QWebIrc][] project, and is the easiest way of entering the Rizon network.

  [qwebirc]: https://qwebirc.org/

To access Rizon via qChat, go to <http://qchat.rizon.net> and start chatting!  However, we recommend you use the following link:

**http://qchat.rizon.net/?channels=werebot&uio=MTY9dHJ1ZSY5PXRydWUmMTI9dHJ1ZQ6c**

With this last big link, you will automatically join the *Werebot* channels upon joining, and the client will be configured minimally for a better and easier experience.

After clicking any of the previous links, you will need to enter your nickname.  If you have followed the [nick registration](#nick-registration) guide on this document, select *Identify to NickServ* on the *Auth* menu and enter your password below.

The rest is common to any other IRC client: A tab will open for general network info, and each channel you join will use an extra tab.  All IRC commands are available as usual.


### HexChat (Desktop)

**HexChat** is a multiplatform open-source desktop client based on XChat.  It is a simple yet powerful client with lots of customization options.

The first thing to do is to download the client from [the official site][HexChat] and proceed to install it.  Be sure to select and install the *Python 2.7 Plugin* during installation.

  [HexChat]: https://hexchat.github.io/downloads.html

When you first launch the client, the *Network* view opens.  Here, you can configure the nickname you want to use and any alternatives to automatically use if your original nick is not available for any reason.  This is also where you select which networks to use and how to connect to them.

Search for *Rizon* in the list, select it and click on *Edit*.  Modify settings in the following ways:

  + In the top of the dialog, click on the *Autojoin Channels* tab.  Here, add the channel `#werebot`.  No passwords are required.
  + Mark the *Connect to this netweork automatically* to automatically join Rizon on launch.
  + Mark the *Use SSL for all the servers on this network* to always use encrypted connections.
  + Mark the *Accept invalid SSL certificates* to allow self-signed certificates (like the one Rizon uses).
  + Either mark *Use global user information* or enter your desired nicknames for this network.
  + In the *Login method* dropdown, select *NickServ*.  Any of the two options works in Rizon.
  + In the *Password* box, enter the password you used in the [nick registration](#nick-registration) section to register your nickname.  If you have not registered your nickname yet, leave it blank.

After you close the *Edit* dialog, click on the *Favor* button and mark the *Show favorites only* to hide other networks from the list.

You should now click *Connect*, which will open the main client window.  The rest is common to any other IRC client: A tab will open for general network info, and each channel you join will use an extra tab.  All IRC commands are available as usual.

If you choose to install HexChat, there's a [helper script](https://gist.github.com/Darkhogg/333ca79ee42dfd7c15d5) available that will make the user experience a bit better.

This script will make you send all commands directly to the bot instead of them being written in the channel and will automatically join any channels to which the bot invites you.


IRC Basics
----------

> TO-DO

### Nick Registration

Nick registration allows you to register a nickname so that it is protected and only you are able to use it.  To do it, Rizon and most other networks provide the `NickServ` IRC service.  Interaction with the service is performed via regular IRC messages, as the service itself is represented as a user in the network.

To get help about any the commands that `NickServ` offers, write `/msg NickServ HELP`.  To get help about a specific command, write `/msg NickServ HELP command`, where command is the name of a command.

#### 1. Registration

To register the nickname you are currently using, you need to use the `REGISTER` command:

```
/msg NickServ REGISTER <password> <email>
```

  + The `<password>` is used for authentication later on.
  + The `<email>` field must be valid.  You'll receive an e-mail on the specified address with a command you must enter in order to validate your account.

#### 2. Identification

After registering and validating the account, whenever you join the network using a registered nickname, you must identify with your password.  If you don't, `NickServ` will change your nick to a different one after a few minutes.

To identify, you must use the `IDENTIFY` command:

```
/msg NickServ IDENTIFY <password>
```

  + The `<password>` is the same you used to register in the previous step.

After this, you are identified and all IRC services and `Werebot` itself will recognize you.


#### 3. Nick Recovering

If your nickname is already in use when you access the network, wither by someone else or by another session opened by you, you might recover control of the nick by issuing the following commands:

```
/msg NickServ RECOVER <nick> <password>
/msg NickServ RELEASE <nick> <password>
/nick <nick>
```

  + The `<nick>` is the nickname you registered and want to recover.
  + The `<password>` is the password you use to identify

This commands will let you recover your nickname.  You must identify afterwards, using the command on the previous step.


#### 4. Automatic Identification

Luckily, most clients come with tools to automatically identify to *NickServ* when you connect, so you don't have to do it manually all the time.

##### Automatic Identification on qChat

When connecting to [qChat](#qchat-web), a dropdown will select the type of authentication to use.  Select *NickServ* and write down your password below.

That's it.  Sadly, you'll need to fill in your password any time you anter the network via qChat.  If you're going to enter frequently, though, it's more than reccommended that you use [HexChat](#hexchat-desktop) instead.


##### Automatic Identification on HexChat

On the *Network List*, which can be opened from the *HexChat* menu, select *Rizon* and click *Edit*.  There, in the *Login Method* dropdown select `NickServ` (any of the two options is ok).  Enter your password below and save the changes.

You will need to restart the client for changes to take effect, but from now on you will identify automatically when you enter the network.

  [rizon]: http://rizon.net