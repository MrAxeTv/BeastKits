# Player Commands

Primary labels are fixed and exclusive: if another command owns `/beastkit` or `/beastkitpreview`, startup/reload rejects that command candidate and retains the previous registration. Alias collisions are non-fatal. For example, when Essentials owns `/kit`, BeastKits logs a warning and drops only that alias while retaining `/beastkit`, `/beastkits`, `/kits`, and Bukkit's `beastkits:` namespaced command mappings.

Aliases, permissions, and whether each command is enabled are configured under config.yml → Commands. The primary labels are hard-coded so plugin identity and namespaced mappings remain stable.

## /beastkit

Aliases: /kit, /beastkits, /kits  
Permission: BeastKits.Command.Kit

| Command | Result |
| --- | --- |
| /beastkit | Opens Menus/kits-menu.yml |
| /beastkit <kit> | Attempts a normal claim at the player's owned/current level |

A normal claim always waits for READY player data, resolves a stable definition snapshot, and rechecks eligibility inside the player/profile/kit mutation guard. A command cannot bypass a cooldown, price, requirement, usage limit, or full-inventory policy merely because the menu previously showed AVAILABLE.

If items/state/payment commit but a post-delivery cosmetic or command action fails, the result is `PARTIAL_SUCCESS`. The player receives `Claim.PartialSuccess` with the request id; BeastKits never tells them the delivered kit failed or invites an unsafe repeat.

Examples:

~~~text
/beastkit Starter
/kit Trailblazer
/kits
~~~

When data is still loading, the command returns the Lifecycle.Loading language message and does not perform a synchronous storage read.

## /beastkitpreview

Alias: /kitpreview  
Permission: BeastKits.Command.Preview

| Command | Result |
| --- | --- |
| /beastkitpreview <kit> | Opens the cached owned level, starting level, or first defined level |
| /beastkitpreview <kit> <level> | Opens the requested visible level |

Examples:

~~~text
/beastkitpreview Trailblazer
/kitpreview Trailblazer 3
~~~

Preview contents cannot be moved into the player's inventory. Previous/next controls switch levels, the back button returns to the previous session, and the primary button changes among claim, purchase, upgrade, locked, and maximum states.

## Tab completion

The claim command suggests only visible kits that the player can meaningfully address. Preview suggests visible kit ids and defined levels. Player names are suggested only for administrator parameters that need them. Asynchronous completion is used only where the platform supports it safely.
