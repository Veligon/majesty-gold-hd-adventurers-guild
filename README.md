# Adventurers Guild

Give your heroes somewhere to find their next adventure and earn the gold to pay for it.

Adventurers Guild adds a new building to **Majesty Gold HD**, with a rotating
board of jobs for your kingdom's heroes. Deliver supplies, hunt dangerous
monsters, scout the wilderness, escort travelers, or lend a hand around town.
Heroes choose their own work and return to the Guild to collect their reward.
The Guild includes custom building artwork and a dedicated generic quest system and list panel support.

## Getting started

Download [AdventurersGuild-1.0.0.zip](dist/release/AdventurersGuild-1.0.0.zip)
([SHA-256 checksum](dist/release/SHA256SUMS.txt)).

This mod requires **Majesty Mod Manager 0.3.6 or newer**. Install it from
[GitHub Releases](https://github.com/Phantomstar721/majesty-gold-hd-mod-manager/releases/latest)
or [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3793024054).
If the latest Manager download is older than 0.3.6, wait for a compatible
release before installing this mod.

1. Subscribe to Adventurers Guild on Steam Workshop, or extract the
   `AdventurerGuild` folder from the release ZIP into
   `Documents\My Games\MajestyHD\Mods`.
2. Select **Adventurers Guild** in the Manager's **Merge** tab and choose
   **Prepare Selected Mods**.
3. Use **Launch Majesty** in the Manager to play.
4. Build an Adventurers Guild for **3,000 gold**. It starts **closed**;
   click **Open** when you are ready for heroes to take quests.

Use either the Workshop copy or a local copy, not both. Continue launching
through the Manager while using this mod.
For manual installation, use the packaged release ZIP, not GitHub's automatic
**Source code** download.

## Running your Guild

- One Guild may exist per player, including one under construction.
- The board draws from **16 quest types**, posting up to **six different
  eligible types** when built or refreshed. Fewer appear when the map cannot
  support six distinct types.
- **Refresh costs 500 treasury gold** and replaces all unclaimed offers.
- **Auto Restock starts off.** Enable it to refill an empty board while the
  Guild is open. It waits until you can afford 500 gold and charges only when
  new offers are posted. If no quests are eligible, it waits before trying again.
  It does not cancel quests heroes have already accepted.
- There is **no Guild-wide limit** on active quests. Each hero may hold one
  quest, and each offer can be claimed by only one hero.
- Closing the Guild stops new pickups. Heroes already on quests may still
  finish and return for payment.
- If a hero dies with an unfinished quest, it returns to the board when its
  remaining objectives are still valid. These returned offers can take the
  board beyond six entries until the next Refresh.
- Heroes act autonomously. Posting a quest does not guarantee an immediate
  volunteer, and danger or a changing world can prevent completion.

Quest rewards below are paid to the completing hero on return to the Guild.
They are separate from ordinary loot, flag payouts, and other activity rewards.

## Quests

| Quest | Guild reward | Objective |
| --- | ---: | --- |
| Royal Dispatch | 100 gold | Deliver royal orders to one of your buildings. |
| Supply Run | 150 gold | Visit two of your economic buildings of different types. |
| Cleanse the Den | 600 gold | Help destroy a revealed hostile lair. |
| Monster Bounty | 100–800 gold | Help defeat a designated hostile monster; tougher targets pay more. |
| Scout the Lair | 300 gold | Reach a hidden lair and reveal it through exploration. |
| Chart the Wilds | 200 gold | Reach a fixed destination deeper in unexplored territory. |
| Lost Treasure | 100 gold | Find and open a hidden chest, keeping its ordinary rewards too. |
| Border Patrol | 300 gold | Visit two of your defensive buildings some distance apart. |
| Answer the Call | 150 gold | Earn the payout from an attack or exploration reward flag. |
| Watch My Back | 600 gold | Support another hero for one day of qualifying duty. |
| Caravan Guard | 300 gold | Escort a caravan and be nearby when it delivers to market. |
| Pest Control | 150–600 gold | Help defeat three nearby low-threat monsters; reward is their combined threat ranks × 50. |
| Field Testing | 250 gold | Use two different qualifying potions during normal activity. |
| Hold the Line | 400 gold | Guard a defensive building for one day of actual duty. |
| Tournament Trial | 200 gold | Complete a tournament; winning is not required. |
| Trade Route Survey | 300 gold | Visit a trading post and then its destination market. |

### A few useful details

Heroes choose work suited to their abilities. Hunting, caravan escort and
guard duty require combat-capable heroes. Scouting requires at least 200 sight
and normal movement at least as fast as a Healer. Attack flags use the combat
requirement; exploration flags use the scouting requirement. Delivery and
building visits remain open to all heroes.

Field Testing requires access to two different potion types the hero can
naturally use. Tournament Trial checks suitability for the current event and
the entry fee. The board considers suitable heroes even when they are busy;
they do not need to be idle when an offer is generated. Already accepted quests
keep their existing completion and return behavior.

Combat quests require the assigned hero to be nearby when the target is
defeated. Another hero killing it across the map does not earn quest credit.
A successful Zoo capture can count as the defeat; charming a monster into a
friendly unit does not.

Supply Run recognizes Marketplaces, Blacksmiths, Inns, and compatible modded
economic buildings. Border Patrol can use Guardhouses, Ballista Towers,
Wizard Towers, Dwarven Settlements, and Outposts that are not acting as the castle.

Watch My Back pairs a faster follower with a slower target and prevents
simultaneous support assignments to the same hero. Heroes can consider the offer
if another valid companion exists, even when its original target is unsuitable.
At pickup, it rechecks the pairing and prefers a hero
currently exploring or fighting over one resting or visiting buildings. If none
qualify, it keeps the original eligible target or chooses another eligible hero.
Speed and ownership requirements still apply to every fallback. Guard and support
duty count qualifying time, not time spent fleeing or away recovering.

Healers on Watch My Back use their normal follow-and-heal behavior instead of
joining their companion's attacks. They retain their usual self-healing and
danger responses. Support within their healing range counts toward duty;
waiting outside while their companion rests indoors does not.

Compatible custom hero mods can add their own Watch My Back pairing rules and
support abilities. This lets support specialists assist with their class
abilities instead of being forced into ordinary combat. Other classes without
this optional integration keep their existing behavior.

Field Testing becomes available when a potential hero has two distinct
qualifying potion sources. Healing potions must already be carried; eligible
Bazaar potions may be carried or researched. Buying a potion does not count,
and the quest does not force heroes to drink potions just to finish it.

## Credits

“Hello, friend!” performed by **Kitty Jones**, from
[Kitty Jones – Voice Pack 1](https://kittyjones.itch.io/kittyjones-pack1), used
with credit under the creator's terms.

Sword draw by **SamsterBirdies**,
[Sword draw unsheathe](https://freesound.org/people/SamsterBirdies/sounds/581594/),
CC0. Full audio attribution is included in the download's `CREDITS.txt`.

Majesty Gold HD and its original assets belong to their respective owners.
