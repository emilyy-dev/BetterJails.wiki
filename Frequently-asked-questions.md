# How do I...?

## Give a permission group to jailed players

This is what the `changeGroup` and `prisonerGroup` and config options are for. Enable `changeGroup` by setting it to `true` and set `prisonerGroup` the name of the group that should be added. Now, whenever a played is imprisoned, they will be added to that group, and removed from it automatically when released.

This feature requires [Vault](https://dev.bukkit.org/projects/vault/files) and a permission plugin, like [LuckPerms](https://luckperms.net/), to be installed on the server.