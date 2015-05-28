The way players communicate their actions to the bot is through the use of *commands*.  All commands start with a `!` character and will be listened to at all times.

During the day and when not playing, all commands related to the game can be issued directly in the main `#werebot` channel.  However, during the night, this channel is silenced to avoid accidentally disclosing your character by writing commands there.  Instead, commands must be issued either on the `#werebot.lair` (if you are a werewolf) or directly to the bot.  for the latter, there are two options:

  + Opening a private message window with the bot (`/query Werebot`) and writing commands there.
  + Sending the message directly by prefixing your command with `/msg Werebot`. For example, `/msg Werebot !see John` would issue the `!see John` command.

The second option is recommended, as having a private conversation with the bot will make any messages from it be sent there instead of to your currently open window, making it more difficult for you to keep track of the game.

Commands that need arguments are specified in the list as `!command <argument>`.  The angular brackets there (`<` and `>`) must not be included in the command itself: they're only informative of that being an argument.

Basic
-----

### `!play`

Starts a new game if one is not currently active.  Whoever issues this command automatically joins this game.

This command is aliased as `!p`.

### `!join`

Joins the current game if one is active and in the initial joining period.  This command will fail if the game is already in progress or a game has not been started.

This command is aliased as `!j`.

Common
------

### `!vote <target>`

Votes for *&lt;target>* to be lynched.  *&lt;target>* might be `-` in order to vote for no one but still count as a vote.

Voting can only be performed once, and will fail if you try to vote twice in the same day.  Note that this is true even if you vote blank.

When every player has voted, the voting round will end early.  When voting ends, the player with the most votes is selected for lynching.  If there's a tie, the sheriff, if present, must select who will die.  If the sheriff decides to vote blank or there's no sheriff, the tie will remain unresolved and nobody will die.

This command is aliased as `!v`.

Character Specific
------------------

### `!attack <victim>`

If you are a **werewolf**, vote to attack a *&lt;victim>*.  This command can be re-issued if you decide to change your vote later.  You might also vote blank using `-` as the *&lt;victim>*.

However, as soon as every werewolf has voted and there is no tie, the phase will end without giving you the chance of changing your vote.  The reason changing your vote is enabled is so you can resolve ties manually.  If a tie is not resolved as the attacking time ends, a random player from the most voted will die.

This command must be issued during the night, so be sure to do it directly to the bot or in the `#werebot.lair` channel!

This command is aliased as `!a`.


### `!see <target>`

As the **seer** and during the night, reveal the role of *&lt;target>*.  You might skip this ability by specifying `-` as the *&lt;target>*, even if it doesn't really makes much sense.

Note that you can reveal any player's role except yours , even if you already saw that player's role previously.  It's up to you not to screw up.

This command must be issued at night, so be sure to do it as `/msg Werebot !see <target>`.


### `!life <target>`

As the **witch**, uses your life potion to prevent the death of this night's werewolves victim.  If you don't want to save them, specify `-` as the *&lt;target>*.

You *must* specify the name of the current victim as a precaution to ensure you know who you're saving. Don't worry, you will be informed of who the victim is tight before you're turn.

Saving someone gives you the advantage of knowing that they're not werewolves.  Nobody but you and the werewolves will know they were about to die, not even themselves!  Be wise, though, as you only have **one** life potion for the duration of the game!

> Discuss if the witch should know the victim of the werewolves after using the life potion at [issue #1](https://github.com/Darkhogg/werebot/issues/1)

Also note that the potion only protects him from the attack of the werewolves, but they will die from other causes such as suicide or a shotgun shot.

This command must be issued at night, so be sure to do it as `/msg Werebot !life <target>`.


### `!death <target>`

As the **witch**, uses your death potion to kill anyone.  If you don't want to kill anyone, specify `-` as the *&lt;target>*.

You are not allowed to kill the werewolf victim for this night for obvious reasons, but otherwise can kill anyone but yourself.  The cause of the death will be public, so be careful!  Be wise, too, as you only have **one** death potion for the duration of the game.

> Discuss if the witch should know the victim of the werewolves after using the life potion at [issue #1](https://github.com/Darkhogg/werebot/issues/1)

This command must be issued at night, so be sure to do it as `/msg Werebot !death <target>`.

### `!revenge <target>`

As the **hunter**, allows you to use your last breath to grab your shotgun and kill whoever you want.  If you don't want to avenge your death, you can specify `-` as the *&lt;target>*.

> Discuss whether the hunter should be allowed to kill at any time he dies or only when lynched on [issue #2](https://github.com/Darkhogg/werebot/issues/2)

This command might be issued during the night, but when issued during the day, it will be issued *after your death takes effect* and therefore you won't have a voice.  Remember, then, to issue it as `/msg Werebot !revenge <target>`.

This command is aliased as `!rev`.


### `!love <target1> <target2>`

As **cupid**, during the preparation phase, lets you select two lovers.  Both *&lt;target1>* and *&lt;target2> might be `-`, letting the bot select the lover randomly.

The selected lovers will commit suicide if the other one dies, killing himself instantly.  They will become a side of their own, winning if they're the only ones alive.  This is specially important if they're initially on different sides, such as one being a werewolf and the other a villager.

Cupid itself *can* be one of the lovers.  They can't be both the same player.

This command must be issued during preparation time, so be sure to do it as `/msg Werebot !death <target>`.