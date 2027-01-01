---
description: How to claim land on VilleMC (survival)
icon: shovel
---

# Land Claiming

Your builds are your business. Claiming land protects it from griefers, thieves and unwanted guests, without needing staff. Claim borders are shown with particles and blocks so they are easy to see.

<figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

### Getting Started

Every new player starts with **100 claim blocks** and earns **100 more per hour** of playing. The more you have, the more land you can protect.

To **create a claim**, hold a **Golden Shovel** and right-click two opposite corners of the area. Claims must be at least 5 blocks wide and cover at least 100 blocks.

To **resize a claim**, right-click one of its corners with the Golden Shovel, then right-click where that corner should go.

To **inspect a claim** or check if land is already taken, hold a **Blaze Rod** and right-click a block.

The Claim Kit in `/kits` has both tools.

### Claim Commands

* `/claim` - Create a claim around you while holding a Golden Shovel.
* `/claimslist` - View all your claims and claim blocks.
* `/expandclaim <amount>` - Grow your claim in the direction you are facing.
* `/claimcolor` - Change the color of your claim border.
* `/abandonclaim` - Delete the claim you're standing in and get the blocks back.
* `/abandonallclaims` - Delete all of your claims at once.
* `/transferclaim <player>` - Give the claim to another player.

### Trust Commands

Stand in your claim and use these to let other players in:

* `/trust <player>` - Full build and break access inside your claim.
* `/containertrust <player>` - Access to chests, furnaces, crafting tables, and animals, but no building.
* `/untrust <player>` - Remove a player's access to your claim.
* `/untrust all` - Remove everyone's access at once.
* `/trustlist` - See who has access to the claim you're standing in.

Only trust people you know. Anyone with full trust can take and break anything in the claim.

### Subdivisions

You can divide your claim into smaller sections with their own trust, which is useful for shared bases, shops, or towns.

* `/subdivideclaims` - Switch your Golden Shovel to subdivision mode, then mark two corners inside your claim.

To go back to normal claiming, switch to another item and then back to the shovel.

### Claim Flags

Flags change how your claim behaves. Stand in your claim and use `/setclaimflag <flag>` to turn one on, `/unsetclaimflag <flag>` to turn it off, or `/listclaimflags` to see what is active.

### Useful Flags

* `NoMonsterSpawns` - Prevents hostile mobs from spawning inside your claim.
* `EnterMessage <text>` - Display a message to anyone who walks into your claim.
* `ExitMessage <text>` - Display a message when someone leaves your claim.
* `NoEnter` - Prevent other players from entering your claim.
* `NoFlight` - Disable flight inside your claim.
* `NoHunger` - Prevents hunger from draining inside your claim.
* `AllowPvP` - Enable PvP inside your claim. Eternal rank only.

Some flags need a certain rank.

### Tips and Good to Know

* Your claim blocks accumulate automatically the longer you play.
* Unclaimed land is **not protected**. Always claim your builds before logging off.
* Claims extend all the way to the sky limit so no one can build over you.
* Explosions from TNT and creepers cannot damage blocks inside a claim by default.
* Animals and crops inside your claim cannot be harmed or trampled by other players.
* You can check how many claim blocks you have with `/claimslist`.
* Claims can expire if you don't log in for 60 days, so check in now and then.
