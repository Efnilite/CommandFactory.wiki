## Arguments

Commands have support for interchangeable arguments. This means you can add a command that supports user input.

Example:
```yml
alias: /tpup %player-1% %height-2%
command: /tp %player-1% ~ ~%height-2% ~
```
In this case, `%player-1%` gets replaced by the player, and `%height-2%` gets replaced by the height the player will go up by. You can change the name, as long as the order is the same. `%xyz-1%` must be the first thing which gets replaced in the main command. `%abc-2%` must be the second, etc.

```yml
alias: /ban %player-2% %reason-1%
command: /examplebanplugin:ban %reason-1% %player-2%
```
Here `%player-2%` is the second thing in the main command, and `%reason-1%` is the first.