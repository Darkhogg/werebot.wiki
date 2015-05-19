The **Werebot** acts as the moderator of a *Werewolves* game, listening to commands and informing of everything that happens in the game.  A game consists of an initial preparation phase, followed by alternating day/night phases.

Game Phases
-----------


### Preparation

The preparation phase represents the game preparation that usually takes place before the game starts, as well as part of the first night when some character perform certain actions.

Initially, all players that want to play have a small time window to join using the [[!join|Commands#join]] command.
When everyone has joined or the time ends, the bot informs each player of their role, as well as any piece of information each role might be entitled to (e.g., werewolves know each other).

Afterwards, the bot removes operator and voice modes from everyone in the channel and sets the moderated flag, so that nobody can speak in the channel.  Any character that need to perform an action in these circumstances can do it privately to the bot (`/msg Werebot !command`).


### Night

When the night starts, the main channel is silenced so that nobody can talk.  Werewolves should join the secondary channel indicated by the bot and perform their actions there, while every other character can message the bot directly (`/msg Werebot !command`, see the [[Commands]] section for more info).

### Day

When the day starts, anyone still alive is given voice again, while dead players remain silent until the game ends.  At the start of the day, the bot announces the deaths that took place during the night and any new ones derived from these.  Afterwards, players have some quiet time to speak and decide who should die.  After a minute or so, the bot announces that the town is angry and want somebody dead, and players can start to use the [[!vote|Commands#vote]] command to select who they want to lynch.  At the end of the voting time, the player with the most votes die.  If there's a tie, then nobody dies.
Characters
----------


### Villagers


### Wolves


Victory
-------