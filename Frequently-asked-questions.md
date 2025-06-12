# How do I...?

## Grant/deny a permission group to jailed players

This is what the `changeGroup` and `prisonerGroup` and config options are for. Enable `changeGroup` by setting it to `true` and set `prisonerGroup` to the name of the group that should be added. Now, whenever a played is imprisoned, they will be added to that group, and removed from it automatically when released.

This feature requires [Vault](https://dev.bukkit.org/projects/vault/files) and a permission plugin, like [LuckPerms](https://luckperms.net/), to be installed on the server.

## Prevent prisoners from leaving jail

This can be done using [WorldGuard](https://enginehub.org/worldguard).

 * Select an area for your jail ([read more about that here](https://worldguard.enginehub.org/en/latest/regions/quick-start/#selecting-areas)).  
 * Create a region for that jail, using `/rg define jail`. It can have any name, but for this guide, the name `jail` will be used.  
 * Add the prisoner group as a member to that region using `/rg addmember jail g:prisoner`. Substitute `prisoner` for the name of your prisoner group, or read [How do I give a permission group to jailed players?](#give-a-permission-group-to-jailed-players) for more information.
 * Prevent walking out of the region for prisoners using `/rg flag jail -g members exit deny`.
 * *(Optional)* Prevent teleportation out of the region via commands (such as `/home` or `/spawn`) using `/rg flag jail -g members exit-via-teleport deny`.
 * *(Optional)* If your jail region does not have a larger protected region around it, consider disallowing prisoners to build in the jail using `/rg flag jail -g members build deny`.