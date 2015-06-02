IRC Clients
-----------

### Web

### HexChat


IRC Basics
----------


### Nick Registration

> **Note**: This section contains specific information about [Rizon][], the network used for the official *Werebot*.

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


  [rizon]: http://rizon.net