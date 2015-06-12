The **Werebot** acts as the moderator of a *Werewolves* game, listening to commands and informing of everything that happens in the game.  A game consists of an initial preparation phase, followed by alternating day/night phases.

> This game takes place entirely in an IRC channel.  If you don't know what that means or have some doubts about how to access the channel, read the [[IRC how to guide]].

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

When the day starts, anyone still alive is given voice again, while dead players remain silent until the game ends.  At the start of the day, the bot announces the deaths that took place during the night and any new ones derived from these.  Afterwards, players have some quiet time to speak and decide who should die.  After a minute or so, the bot announces that the town is angry and want somebody dead, and players can start to use the [[!vote|Commands#vote-target]] command to select who they want to lynch.  At the end of the voting time, the player with the most votes die.  If there's a tie, then nobody dies.

Characters
----------


### Villagers

Villagers are regular human beings with no special characteristics.  They live in fear of the werewolves, who already killed most of the town, and every day gather at the town plaza to discuss who might be a werewolf and kill them.

Every player in the game must behave as if they were a plain villager: Werewolves so that they're not immediately killed by the town, and characters with special abilities so that werewolves don't kill them in the night.

The only action villagers can take, along with everyone else in town, is to [[vote|Commands#vote-target]] who they want to lynch that day.


### Werewolves

Werewolves are regular citizens during the day, but at night, they become blood-thirsty wolves.  They will kill a villager every night unless stopped.

At night, wolves will discuss who they want to attack and kill at their own private IRC channel.  when they're done talking, they can [[vote who to kill|Commands#kill-victim]].  If they don't reach consensus, the most voted villager will be attacked; if a tie happens, a random victim will be chosen from the most voted villagers.


### The Thief

> **TO-DO**


### Cupid

> **TO-DO**


### The Seer

> **TO-DO**


### The Kid

> **TO-DO**


### The Witch

> **TO-DO**


### The Hunter

> **TO-DO**


Victory
-------

All characters are added, at the start of the game, to a *side*.  Sides are the different groups of people that might win or lose the game, and a single player might belong to multiple sides.

There are a certain number of conditions that make sides winners or losers.  The game end when a side wins or when no players remain in the game.

In order to determine who wins or loses, the game follows this reasoning:

  - If any of the player sides has lost, the player loses.
  - *else*, if any of the player sides has won, the player wins.
  - *else*, the player loses.

Unless stated otherwise, dead players win when their side wins.

### The Town

The town is composed by the villagers and most of the special roles.  In order to win, the town must kill every werewolf in the game as well as the flutist.


### The Werewolves

The werewolves are composed by all wolves in the game, as well as any players that have converted to a werewolf during the game, such as the savage kid or an infected  player.  In order to win, the werewolves must kill all other players.


### The Lovers

The lovers are composed by the two people designated by Cupid at the start of the game.  The lovers preserve their original sides and can, as long as they remain alive, win normally as part of the town or the werewolves.  They **must**, however, be alive at the end of the game in order to win.  If they are the only players alone at the end of the game, they win.


### The White Wolf

> **TO-DO**

### The Flutist

> **TO-DO**