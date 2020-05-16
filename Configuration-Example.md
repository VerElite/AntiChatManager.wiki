# Configuration Section

## settings.yml Explainations on the hard section.

each path section has its own job. what to do here is to exactly understand what does it mean by this path section. Let's get started.

### Global

```
do-runcommands:
- 'tempmute {PLAYER} 2minutes for Breaking rules.'
```

command would do a run after someone tried to break rules. This is optional. by removing this path, it shouldn't run the command

### AntiSpam

`countchatwarning: 5` - If the player has sent about 5 messages before the cooldown timing. they receive a warn.

`cooldown: 5` - it tooks 5 seconds to reset the warning system.

__KICK__

`kickDelay: 10` - They can rejoin back the server after 10 seconds.

`max-warning: 2` - Receiving the max amount of warning could be getting kicked out of the server `(Things works if you enable kick system)`


### AntiCaps

`countcapswarning: 4.0` - 4 big capital would cancelled the messages. `NOTE:` **Player can bypass it if there is more small capital than a big capital in 1 message**

### AntiMessages

`max-length-per-letter: 60` - if the messages gets over 60 letters in 1 sent. it would cancelled the messages.
`max-length-per-word: 7` - if the messages gets over 7 words in 1 sent. it would cancelled the messages.

### AntiDelay

`cooldown-default: 3` - if the player has no permission, they would have 3 seconds of delay.
```
delay-perms:
- 'chatmanager.antidelay.chat.3'
- 'chatmanager.antidelay.chat.6'
```

- check if the player has the permission above. **Format:** `<permission>.<delay>`

### AntiSimilar

`resetlastmessages-at: 4` - the player can use the word back after has sent 4 messages. But only the 1st message are allowed to use back. `Loops`