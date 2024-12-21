**This is pretty straight-forward.**
All of this is inside `subcommands.yml`.

The commands under `as-prisoner` will be executed as if the prisoner performed them, and the ones
under `as-console` will be executed as if they were sent from the console.

All the commands under `on-jail` will be executed when the player is sent to jail; and the ones
under `on-release` will be executed when the player gets released from jail.

**All the commands will only be performed when the player is online. If they are jailed/released
while offline, they will be executed when they get online.**