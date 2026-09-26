# 🚀 Cosmic Ascendancy: A Player's Guide to the Eclipse Crisis

![Version](https://img.shields.io/badge/version-2.0.0-6f42c1?style=flat-square)
![Avorion](https://img.shields.io/badge/Avorion-2.5.13-2f81f7?style=flat-square)

Welcome to the **Cosmic Ascendancy** player guide. This document walks through the major endgame features in this expansion: the Eclipse Crisis, the Ascendancy Forge, and the Ascendancy Beacon megastructure.

> [!TIP]
> For exact numbers and mechanic-by-mechanic detail, see [`WIKI.md`](WIKI.md). For the story behind it all, see [`Ascendancy_Lore.md`](Ascendancy_Lore.md). See [`README.md`](README.md) for installation.

---

## 📑 Table of Contents
- [📖 The Ascendant Campaign](#-the-ascendant-campaign)
- [🌑 The Eclipse Crisis](#-the-eclipse-crisis)
- [🎵 The Choir & Endgame Additions](#-the-choir--endgame-additions)
- [🏰 Eclipse Citadels](#-eclipse-citadels)
- [📈 Dynamic Faction Expansion](#-dynamic-faction-expansion)
- [👑 The Fallen Empire Awakening](#-the-fallen-empire-awakening)
- [🧬 Remnant Escalation](#-remnant-escalation)
- [🛠️ The Ascendancy Forge](#-the-ascendancy-forge)
- [🌌 The Dark Sector](#-the-dark-sector)
- [🗼 The Ascendancy Beacon](#-the-ascendancy-beacon)
- [⚔️ Defeating Nemeses](#-defeating-nemeses)
- [🛡️ Automating Defense](#-automating-defense)
- [💻 Player Commands](#-player-commands)
- [🤝 Synergies & Integrations](#-synergies--integrations)

---

## 📖 The Ascendant Campaign
<details>
<summary><b>Click to expand</b></summary>

Defeating the Wormhole Guardian and unleashing The Eclipse doesn't leave you to fight alone. You're intercepted by **Aegis, The Ascendant Envoy**, an ancient AI construct built by the creators of the dimensional prison.

- **Priority Mail Dispatch:** Instead of a radio message, Aegis sends a Priority Mail straight to your inbox with secure rendezvous coordinates.
- **Safe Rendezvous Sectors:** You fly to these sectors to meet her projection. Aegis and every major story boss always spawn in isolated, "empty" sectors, 5 to 30 jumps away, rather than contested faction territory.
- **A 5-Mission Campaign, Plus an Intro:** After an initial contact stage, Aegis guides you through a fully-scripted 5-mission campaign covering the origins of The Eclipse, the location of the Ascendancy Forge, the Citadel threat, and the incoming World-Eater.
- **Serious Rewards:** Every completed campaign objective, debriefed back with Aegis, pays out credits (scaling up to 25 million) and high-tier subsystem or turret drops (up to Legendary rarity) straight into your cargo hold.
- **Independent Multiplayer Progress:** Playing with an alliance does not merge campaign state. Every player receives their own coordinates, mission progress, completion state, and reward receipts. You can still fight together, but another player's dialogue or reward cannot advance yours.
- **Safe Recovery:** Stable mail and encounter identifiers prevent repeated messages and duplicate rewards. If a restart lands in an operation that cannot be proven complete, the affected player is held for administrator review instead of being guessed forward.
</details>

---

## 🌑 The Eclipse Crisis
<details>
<summary><b>Click to expand</b></summary>

The **Eclipse** is a hyper-advanced, hostile faction that dynamically targets sectors with high player or AI faction value. Their ships are jet-black monolithic structures accented by crimson energy fields.

### ⚔️ Combat Mechanics
- **Void Shields:** Incoming physical damage (Cannons, Bolters, Chainguns) is reduced by 80%. High-tier Energy, Antimatter, or Plasma weapons are your reliable way through.
- **Armor Plating:** Base Hull HP runs 2.5x a vanilla ship of the same volume.
- **Weaponry:** The Eclipse fields massive EMP lasers and high-velocity Plasma Artillery, both brutal against your shields.

### 🌌 Ancient Eclipse Abilities
Five class-specific mechanics make the Eclipse feel like more than a reskinned AI faction:
- **Dark Matter Blink (All Ships):** After taking 15% burst damage within one second, the ship blinks 5-10km away to escape, leaving a Void Rift behind (45-second cooldown).
- **Ethereal Phase-Shift (Interceptors & Phantoms):** Upon shield break, these vanguards phase out of reality for 4 seconds, becoming an invincible void-shadow while they reposition and regenerate 25% of their max shields.
- **Adaptive Resistance (Defilers & Artillery):** These heavy combatants track incoming fire. Taking 5% Hull damage from one element (say, Plasma) triggers 15 seconds of resistance to it, healing back 50% of what they take.
- **Void Siphon Aura (Carriers, Cruisers, Dreadnoughts, Juggernauts, Harbingers, and the World-Eater):** These command-class ships project a 10km draining field, pulling shields (then hull, once shields are down) from every nearby player ship to heal themselves.
- **Singularity Implosion (the same command-class ships above):** On death, their reactor collapses. After a 3-second warning, it detonates for 15% of max hull as true damage to everything within 15km.

### 🚨 The World-Eater Doomsday Event
Every 3 to 5 hours of active playtime, the Eclipse launches a **World-Eater** (a massively scaled Juggernaut) at a populated player sector. The global timer automatically pauses if no players are online, protecting dedicated servers.
- 🤝 **Scales With Your Group:** A solo fight stays exactly as tuned. Every extra defender present when it spawns raises Shield Durability, Hull Durability, and damage on a curve that tapers as your group grows, so a duo barely notices the difference, a full alliance faces a genuinely harder fight instead of trivializing it, and even a packed dedicated-server raid keeps climbing in difficulty instead of hitting a wall.
- 🛡️ **Royal Escort Fleet:** The World-Eater doesn't travel alone. It arrives with Carriers, Artillery, Defilers, and Interceptors.
- 💪 **Apocalyptic Durability:** Its physical volume is scaled up 5x, which works out to roughly 125x native Hull HP.
- 🔥 **The Boss Encounter:** Unlike lesser Eclipse ships, the World-Eater relies purely on its colossal 5.9-kilometer hull and its mechanics:
  - **⛓️ Anchor Pylon Tethers:** On spawn, the World-Eater summons 4 Eclipse Juggernauts. Until all 4 are destroyed, the boss is **100% invincible**, tethered to them by purple lasers. It regains that same invincibility twice more during the fight: 2 fresh Anchor Pylons spawn at 50% Hull and again at 25% Hull, and each time the boss stays invincible until those new tethers are also down.
  - **Nemesis Protocol:** You can't burst it down. Overwhelming burst damage engages the Nemesis Protocol, cutting incoming damage by 90%.
  - **World-Breaker Laser:** A colossal coaxial laser that obliterates anything in its 15km path, dealing 100% max shields and 50% max hull damage.
  - **⚡ Quantum EMP:** Periodically targets a random player with a cyan glow. After 3 seconds, it erupts, stripping 100% of their shields and 25% max hull.
  - **⚫ Gravity Anomaly:** Periodically spawns a dark purple black hole at a player's location, pulling ships toward the center and draining 5% max hull per second while you're caught in it.
  - **💥 The 6-Phase Gauntlet:** As its hull drops, it triggers escalating desperation mechanics:
    - **80% HP:** Spawns 5 Defiler Escorts.
    - **70% HP:** A Dark Matter EMP strips 50% of shield capacity from everyone in the sector.
    - **60% HP:** Deploys 4 Eclipse Assassin Hunter-Killers.
    - **50% HP:** Blinks away, heals up to 5% of its max hull, and spawns 2 fresh Anchor Pylons (invincible again until they're down).
    - **35% HP:** Blinks again, fires a second global EMP, and enters an **Enraged state** (+50% Fire Rate, +50% global damage), projecting a 15km sector-wide Dark Matter Aura that drains hull from every hostile ship inside it.
    - **25% HP:** Spawns 2 more Anchor Pylons, invincible one last time.
- ☠️ If the World-Eater isn't destroyed within 20 minutes, the sector is wiped: every non-player entity is deleted, players are reduced to 1 HP, and the sector falls to Eclipse control.
- **🕊️ The Grace Period:** After a World-Eater event, win or lose, the whole galaxy gets a **10 real-time hour Grace Period**. The Doomsday clock pauses completely, so you can rebuild without fear of an immediate second strike.

### 📡 The Summoning Beacon
If you'd rather face the ultimate threat on your own terms, you can summon it directly.
- **Raid Summoning:** Jettisoning an **Eclipse Datacore** from your cargo hold into space acts as a quantum beacon. If no other Eclipse ships are in the sector, the datacore collapses, tearing open a hyperspace rift and summoning the **Eclipse World-Eater** on the spot.

### 🚨 Invasion Escalation
Once the Eclipse is fully awake, a threat meter fills while players are online, and the Eclipse acts each time it fills: about every 33 minutes at first, and faster the more sectors it holds. While a Citadel Suppression Field is active, it does nothing.
1.  **Personal Ambushes:** Every online player without an active Ascendant Ward has a 40% chance of an ambush, higher the more Eclipse ships they have destroyed. After a short warning, an elite strike team (a Harbinger plus heavy and light escorts) warps into your current sector about two minutes later.
2.  **Expansion:** The Eclipse then picks a sector to take: a 40% Conquest or a 60% Annihilation.
3.  **Eradication:** An Annihilation happens when a player next enters that sector. It deletes every AI-faction station and ship there and leaves Dark Matter Fog, a rift hazard, and an Eclipse guardian. Player and alliance stations and ships are never deleted by it.

### 🌌 Territorial Conquest
The Eclipse's first foothold always appears near the galactic core, where their rupture first tore open. From there, territory spreads outward toward the rim rather than in a random direction. Each conquered sector is either a **Conquest** (a contested siege, if Cosmic War is installed) or an outright **Annihilation** (a total wipe).
</details>

---

## 🎵 The Choir & Endgame Additions
<details>
<summary><b>Click to expand</b></summary>

A handful of things layered on top of everything above, once the Eclipse is awake -- nothing you
need to set up, they're just part of how the crisis plays out.

- 🗡️ **Eclipse Remembers:** Kill enough Eclipse ships yourself, and the Eclipse starts paying more
  attention to you specifically -- Personal Ambushes get more frequent and bring bigger escorts.
- 🎼 **The Choir:** Ambient rumors about the Eclipse get darker and more specific as the crisis
  escalates, and you'll hear a one-time stinger the first time you fly into Eclipse territory.
- 🥷 **The Silent Choir:** A rare, named horror occasionally stalks one player across the galaxy --
  sighted at the edge of your sensors, then gone, three times, before it finally commits to a
  fight. Check `/eclipsestatus` for its last known location.
- 🛡️ **The Ascendant Ward:** A cheap, instant-craft item at the Forge that gets the Eclipse's own
  hunting behavior off your back for 30 minutes -- Ambushes, the Silent Choir, and its draining
  aura all leave you alone. Doesn't hide you from anyone else.
- 📡 **Distress Beacon:** If a Fallen Empire Crusade comes for your territory, every online member
  of your faction gets a mail with the coordinates so you can rally before it lands.
- 🖥️ **The Eclipse: Command Interface:** Interact with your own ship for a full status window --
  everything `/eclipsestatus` shows, plus your personal kill score, Ward timer, and Silent Choir
  history, across four tabs.
- 🏰 **Capital Sieges:** Once your Ascendancy Beacon is up, expect a siege fleet every 3 to 6 hours.
  Defend it for loot and credits; lose it and your global buffs go down with it.
</details>

---

## 🏰 Eclipse Citadels
<details>
<summary><b>Click to expand</b></summary>

When an Eclipse invasion overwhelmingly succeeds, the faction permanently occupies the sector and constructs a Citadel. Its garrison and orbital escorts carry the same combat classes described above, so these are the same abilities, not separate mechanics.

### ⚔️ Eclipse Combat Classes & Abilities
- **Void Siphons:** A 10km draining field. Ships caught inside have their shields drained first, then hull once shields are down, healing the Siphon for a share of what it drains.
- **Singularity Collapse (Dreadnoughts/Carriers):** Their core detonates on death, stripping 15% of your max hull as true damage within 15km. During the 3-second windup, the core acts as a Gravity Well, pulling nearby ships toward the epicenter.
- **Ethereal Phase Shifts (Phantoms/Interceptors):** Upon losing shields, they enter a 4-second invincible Phase Shift and regenerate 25% of their max shields while phased.
- **Adaptive Memory (Defilers):** Their adaptive armor grants compounding resistance to elemental damage types, decaying if they aren't hit by that element for 3 seconds.

### ⚙️ Mechanics
- 🚫 **The Lockdown Matrix:** Citadels generate a sector-wide interdiction field. Ships can't jump out of a Citadel sector until the Citadel is destroyed.
- 💣 **Siege Scale:** Citadels have `200,000,000` base HP (scaling with difficulty) and are surrounded by 4 orbital defense platforms.
- 💰 **Loot & Rewards:** Destroying a Citadel drops 100-250 Ascendant Matter, 3-5 Eclipse Datacores, and 8-12 Legendary turrets and 8-12 Legendary subsystems into the sector.
- ⏳ **Suppression Field:** Destroying a Citadel halts all Eclipse invasions galaxy-wide for a base of 6 real-time hours, plus 2 more hours for every 10 sectors the Eclipse currently holds.
- 🕊️ **Territorial Liberation:** It's not just a pause. The Citadel's own sector, plus any Eclipse-held territory within a 15-sector radius of it, is reclaimed outright, rolling their frontier back for good.
</details>

---

## 📈 Dynamic Faction Expansion
<details>
<summary><b>Click to expand</b></summary>

Vanilla Avorion features a static map. With Cosmic Ascendancy, **civilized AI factions** and **Pirates** slowly and naturally expand their borders over time.
- 🗺️ **Organic Growth:** Civilized factions trace outward from their home sectors to claim contiguous empty sectors, spawning stations and annexing the territory.
- 🏴‍☠️ **Pirate Bases:** Deep space is no longer permanently safe. Pirates occasionally establish Smuggler's Hideouts and Pirate Shipyards in uncharted systems.
- 📰 **News Alerts:** Major territorial expansions broadcast live via the Cosmic Chronicles News Network.
- ⚡ **Zero-Stutter Performance:** Expansion and station generation are queued in the background and materialize the instant a player jumps into the sector, avoiding the lag spikes that traditional background loading causes.
</details>

---

## 👑 The Fallen Empire Awakening
<details>
<summary><b>Click to expand</b></summary>

Left unchecked, the Eclipse conquers or annihilates 75 sectors and evolves into a **Fallen Empire**.
- ⚔️ **Crusades:** Random border skirmishes stop. In their place, the Eclipse launches massive Crusades to hunt down and eradicate major AI faction capitals.
- 🎯 **Player & Alliance Hunting:** A Fallen Empire also occasionally targets a player's or alliance's own sectors, as long as there's an actual station on it, on a much slower cooldown than its AI-faction Crusades so it can't camp the same target back to back. Losing the targeted sector never deletes your stations outright; worst case, it turns hostile (Dark Matter Fog plus an Eclipse garrison) until you clear it back out.
- 🌫️ **Dark Matter Fog:** During an invasion, the Eclipse blankets the sector in Dark Matter Fog, cutting defender radar and jump range in half.
- ✨ **Technological Superiority:** Eclipse forces are immune to natural Subspace Weather (Ion Storms, Solar Flares).
</details>

---

## 🧬 Remnant Escalation
<details>
<summary><b>Click to expand</b></summary>

A galaxy that keeps clearing World-Eaters and Citadels doesn't stay at the same difficulty forever. Every confirmed kill builds toward a **Remnant Tier**, up to Tier 5 (a World-Eater kill counts for three times a Citadel kill).
- 📈 **Escalating Threat:** Each tier adds a modest Shield, Hull, and Damage bump to every future World-Eater and Citadel.
- ⏰ **Shorter Fuse:** Each tier also shrinks the World-Eater's 3-5 hour spawn window, by up to 75 minutes at the maximum tier.
- 📰 **Galaxy-Wide Warning:** Escalating a tier is announced galaxy-wide and via the Galactic News Network. Check `/eclipsestatus` for your current tier and confirmed kill counts.
</details>

---

## 🛠️ The Ascendancy Forge
<details>
<summary><b>Click to expand</b></summary>

The **Ascendancy Forge** is a massive endgame progression system, discovered at the climax of the main storyline. Once operational, it lets you spend raw resources (Avorion, Ogonite, Credits) and Ascendant Matter to synthesize Ascendant weapons and subsystems. They are Legendary rarity; "Ascendant" is part of their names, not a rarity tier.

- **Unlocking the Forge:** Decrypt your first Eclipse Datacore there. Decryption unlocks Forge access; your faction's effective fleet bonus comes from its highest active Ascendancy Beacon tier.
- **Titan Coaxial Superweapons:** Forge the **Ascendant World-Breaker**, a devastating coaxial laser capable of 250,000 continuous damage.
- **Ascendant Neural Implants:** Craft and equip the Neural Implant subsystem, wiring your captain into the ship's core to scale jump reach, fighters, and turrets while injecting extreme velocity.

### 🛠️ Crafting Recipes

- **Ascendant Slipstream Core:** `+500%` Velocity, `+25` Jump Reach, and `-80%` Hyperspace Cooldown. After each arrival in a sector, a 10-second Slipstream Drift adds `+50%` Velocity.
- **Ascendant Aegis Matrix:** `+500%` Shield Durability and `+300%` Shield Recharge.
- **Ascendant War-Drive:** `+10` Armed Turrets, `+5` Any Turrets, `+200%` Energy, and `+50%` Fire Rate.
- **Ascendant Omni-Sensor:** `+20` Radar Reach, `+15` Hidden Sector reach, `+1000%` Cargo Hold, and `+2500` Loot Range. On arrival it reports any databank stashes and claimable asteroids in the sector.
- **Ascendant Swarm Nexus:** `+10` Fighter Squadrons, `+120` Pilots, fighter cargo pickup, and Production Capacity.
- **Ascendant Void-Drill:** `+15` civilian turrets, `+5000` Loot Range and Transporter Range, and `+500%` Energy. Its power draw vents harmless plasma bursts every 60-120 seconds as VFX.
- **Ascendant World-Breaker (Coaxial Laser):** 250,000 continuous damage. Locks your ship's rotation while firing.
- **Ascendant Neural Implant (Subsystem):** +3 fighter squadrons, +15 jump reach, +30% velocity, +10 armed/unarmed turrets.

The Living Relic subsystems above (all but the Neural Implant and World-Breaker) multiply their bonuses as you fly closer to the galactic core and as War Heat rises. *The Eclipse Bane*, a campaign reward, adds `+25%` damage against Eclipse ships.



### ⚙️ Mechanics
- 💰 **Base Crafting Cost:** Credits and ores scale with the Forge's closeness to the galactic core, from `50,000,000` Credits and `500,000` Avorion at the rim up to `300,000,000` Credits and `3,000,000` Avorion at the center, plus a spread of the other ores. Each order also costs 25-50 Ascendant Matter, rolled once when it starts. Your ship's hold must contain 50 Ascendant Matter to begin.
- ⏱️ **Crafting Time:** 24 real-time hours per item, running asynchronously so it continues while you're offline.
- 🧾 **Recoverable Orders:** The server freezes each recipe, owner, requester, costs, sacrifices, seed, success roll, and intended output before work begins. One order may run per Forge. Any authorized member of the owning faction may claim its result into that faction's inventory.
- 🙏 **The Sacrifice System:** Initiating a craft means sacrificing existing Legendary or Exotic subsystems as catalysts.
  - `1x Legendary` = **20%** success rate.
  - `1x Exotic` = **10%** success rate.
  - **Ascendant Scrap:** Short of 100% success rate, the Forge automatically consumes Ascendant Scrap from your cargo hold. Each unit adds **+2%**.
- 💔 **Failure:** A failed craft destroys the sacrificed subsystems and materials, but yields **Ascendant Scrap**, which you can feed into a future attempt.
- 💥 **Wartime Scaling:** Forge output uses Cosmic Vault's galaxy-wide hostility index rather than one player or faction's local heat snapshot. The multiplier remains capped at **10.0x**.
- 🛟 **Interrupted Debit or Claim:** A restart during an unverifiable charge or delivery never repeats the operation automatically. The Forge enters a visible repair state for an administrator to resolve.


### 🏭 Resource Procurement & Factory Overdrive
The Forge runs on **Ascendant Matter**, found only in the dark reactors of Eclipse vessels. Normal Eclipse ships have a chance to drop small quantities; the World-Eater guarantees a large yield.
- **Factory Overdrive:** Feed any factory you own 50 Ascendant Matter to activate "Ascendant Overdrive": a `3.0x` production capacity multiplier for 1 real-time hour.
</details>

---

## 🌌 The Dark Sector
<details>
<summary><b>Click to expand</b></summary>

Once the Eclipse has awakened, the first time you enter a station-free sector within 150 jumps of the galactic core, there is a 20% chance it becomes a horrifying, Dark Matter Fog-choked "Dark Sector."

These sectors are permanently suffocated in Dark Matter Fog and a rift hazard, and heavily guarded: 1-3 Eclipse Citadels, 2-4 Juggernaut, Artillery, and Phantom fleets, and dense asteroid fields. Proceed only with a fleet ready for a real fight.

Once the Eclipse is fully awake, ordinary sectors can also become **Eclipse Strongholds** on a first visit (50% within 75 jumps of the core, 25% within 150, 5-15% beyond). Each holds a Citadel and four defenders.
</details>

---

## 🗼 The Ascendancy Beacon
<details>
<summary><b>Click to expand</b></summary>

Players can construct the ultimate megastructure to anchor their empire: the **Ascendancy Beacon**.

### ⚙️ Mechanics
- 🌍 **Renewable Sector Lease:** An active Beacon renews a 90-second keepalive lease. After a restart, leases are restored in small batches and only after the actual Beacon is verified; stale claims expire instead of loading a sector forever.
- ✨ **Fleet Bonuses:** A faction may have up to three active Beacons, but their bonuses do not stack. The faction's highest active Beacon tier determines its effective fleet bonus.
- 🔺 **Upgrades & Upkeep:** The Beacon upgrades through 5 tiers, each raising the global buffs, but higher tiers demand continuous upkeep in Credits, Avorion, and Ogonite.
- 🛡️ **Sanctuary Field (Tier 3+):** Upgrade to Tier 3 or higher and your Beacon repels Eclipse conquest and annihilation attempts within a radius of it: 5 sectors at Tier 3, 8 at Tier 4, up to 12 at Tier 5. Multiple fields form a union; overlapping coverage does not stack.
- 💸 **Passive Real-Estate Income:** Beacons automatically tax passing AI-controlled freighters. The toll scales with the passing faction's War Heat; factions actively at war pay a `+50%` premium for safe passage through your capital.
- 🏦 **Independent Accounts:** Every Beacon tracks its own upkeep and toll treasury. To avoid notification spam, collected tolls are paid to the owning faction as one lump sum every 45 minutes, alongside that Beacon's upkeep cycle.
- 🛟 **Verified Recovery:** Activations, upgrades, payments, and registry changes are server-authorized and recorded. An interrupted debit enters repair instead of charging twice.
- 🏗️ **Construction:** Follows Avorion's standard station-building mode. Select `Ascendancy Beacon` if you have it unlocked and the required resources.
</details>

---

## ⚔️ Defeating Nemeses
<details>
<summary><b>Click to expand</b></summary>

Facing an Eclipse Dread-Lord takes coordinated firepower, not brute force.
- **Damage Gate:** Dread-Lords cap any single hit at **8%** of their total Hull or Shields, so they can't be one-shot by god-tier weapons.
- **Adaptive Resistance:** Don't lean on one weapon type. Dread-Lords engage a Nemesis Protocol, building a 90% resistance to whichever damage type hurts them most. An escaped Dread-Lord comes back highly resistant to exactly what you hit it with.
- **Hunt the Dread-Lord:** A retreating Nemesis isn't gone. It relocates to a nearby sector to recover, healed back to a meaningful fraction of its hull, and materializes the moment any player enters that sector for a rematch. Finish it off this time for a bounty. Check `/eclipsestatus` for its last known coordinates.
</details>

---

## 🛡️ Automating Defense
<details>
<summary><b>Click to expand</b></summary>

Build an **Ascendant Gateway** (50,000,000 Credits, from the station-building menu) in the sectors you want held. Every 5 seconds it scans for hostile ships. When it finds one and its 2-hour cooldown has elapsed, it warps in Ascendant Guardians, each carrying +200% Fire Rate and +300% Shield Durability, to hold the line until you get back. It keeps at most 3 guardians alive, replacing only the ones that were lost. A Gateway acts only while its sector is loaded, so a sector kept alive by an Ascendancy Beacon is defended around the clock.
</details>

---

## 💻 Player Commands
<details>
<summary><b>Click to expand</b></summary>

Cosmic Ascendancy adds global chat commands that any player, not just admins, can use to track the Eclipse Crisis.

### `/eclipsestatus`
Typing this into chat queries the server and privately prints a full Eclipse Threat Dashboard:
- **Eclipse Holdings & Expansion Threat:** Total sectors conquered or annihilated, and how close the Eclipse is (as a percentage) to its next expansion attempt.
- **Fallen Empire Status:** Whether the Eclipse has become a Fallen Empire, and if so, the coordinates, target kind, and timing of its last Crusade.
- **Nemesis Signature:** The last known coordinates of a currently-fleeing, wounded Eclipse Dread-Lord, if one exists.
- **Remnant Escalation:** The current Remnant Tier and confirmed World-Eater/Citadel kill counts.
- **Citadel Suppression Field:** Remaining time on the invasion suppression caused by destroying an Eclipse Citadel.
- **World-Eater Grace Period:** Remaining time on the Doomsday pause after a World-Eater event.

The dashboard reads one canonical server snapshot; it does not infer progress from old flags.

### `/ascendancyrepair` *(server administrators only)*
This command inspects and resolves ambiguous migration, reward, encounter, queue, Beacon, and Forge
operations. `scan` is always a dry run and returns a repair ID with evidence and permitted actions.
`apply` succeeds only when the administrator has privileges and the affected record revisions still
match the scan.

```text
/ascendancyrepair scan [all|galaxy|player <index>|encounters|queues|beacons|forges]
/ascendancyrepair status [repairId]
/ascendancyrepair apply <repairId> <resume|retry|mark-complete|reissue|abandon>
/ascendancyrepair history [repairId]
```

Potentially delivered rewards are never reissued automatically. The selected action and evidence are
stored in the repair audit.
</details>

---

## 🤝 Synergies & Integrations
<details>
<summary><b>Click to expand</b></summary>

Cosmic Ascendancy is one of the Core 4, and requires **Cosmic Vault**, **Cosmic Overhaul**, **Cosmic War**, and **Cosmic Chronicles** (installing it from the Workshop pulls in the rest automatically). The experience deepens with all of them present:

### Cosmic Series Integration
- 📦 **Eclipse Contraband (Overhaul):** Eclipse Tech pays out **3x** at Smuggler's Markets.
- 💀 **Corrupted Nodes (Chronicles):** Eclipse territories corrupt data caches, doubling their loot but spawning ambushes.
- ⚔️ **Relentless Expansion (War):** Eclipse AI is inherently Imperialist and Vengeful, expanding rapidly and refusing all ceasefires.
- 🌪️ **Hazard Immunity (Vault):** Eclipse Dreadnoughts are immune to Cosmic Vault weather hazards like Solar Flares and Ion Storms.
- 🗺️ **Dead Empire Filter (Vault):** The Eclipse Conquest Engine filters out destroyed empires, preventing Crusades from targeting factions that no longer exist.
- ✨ **Post-Boss Anomalies (Vault):** Destroying the Eclipse World-Eater spawns a persistent Precursor Wreck anomaly for exploration and salvaging.

### Rift DLC Interoperability
- **Rift Spillage:** Eclipse Invasions have a 10% chance to destabilize local space, tearing a subspace rift that drains sector shields. Destroy the **Eclipse Rift Stabilizer** to close the tear and end the hazard.

</details>

---

<div align="center">

[⬆ Back to top](https://github.com/Stormiebox/Cosmic-Ascendancy/wiki/Player-Guide) · [🌌 README](https://github.com/Stormiebox/Cosmic-Ascendancy) · [🚀 Wiki](https://github.com/Stormiebox/Cosmic-Ascendancy/wiki/Features-and-Enhancements) · [📖 Lorebook](https://github.com/Stormiebox/Cosmic-Ascendancy/wiki/Cosmic-Ascendancy-Lorebook)

</div>
