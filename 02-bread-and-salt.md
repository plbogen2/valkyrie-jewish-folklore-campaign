# Scenario 2: Bread and Salt

> **Campaign:** *The Shadow of the Sefer* (Scenario 2 of 4)  
> **Folklore Basis:** *Sefer Hasidim* (Book of the Pious, medieval Ashkenazi lore) — the **Estrie**, a shapeshifting vampiric demoness who lives among the community by day, flies with unbound hair by night, shares wounds between her animal and human forms, and can only be permanently destroyed by placing **bread and salt** or **grave earth** in her mouth.  
> **Players:** 2–5 Investigators  
> **Estimated Playtime:** 90–120 minutes  
> **Difficulty:** Standard / High Tension (Deduction + Survival Horror)

---

## Owned Sets Used (Valkyrie Compatibility)

This scenario strictly uses **only** tiles, monsters, and components from the following owned sets:
- **Mansions of Madness 2e Core Set:** `Foyer`, `Hallway`, `Kitchen`; `Cultist`
- **Beyond the Threshold:** `Bedroom`; `Wraith`, `Thrall`
- **Streets of Arkham:** `Street`, `Alley`, `Storefront` (Apothecary); `Mobster`
- **Sanctum of Twilight:** `Parlor`, `Dining Room`, `Study`
- **1e Core Set (Recurring Nightmares):** `Graveyard`; `Ghost`

*(Zero Forbidden Alchemy tiles or monsters are used.)*

---

## 1. Story & Campaign Hook

### Recap from Scenario 1 (*Sifted Ashes*)
In the ruined study hall of Scenario 1, the investigators scattered ashes to reveal the rooster-footed tracks of the *Shedim* and interrupted a clandestine ritual. Though the minor demons were driven back, one of the cult's couriers escaped into Arkham's Old Merchant Quarter carrying a **silver-bound *Sefer* case**—an ancient manuscript fragment needed to complete a forbidden summoning.

### Inciting Incident
Tracking the courier's bloodied trail through the rain-slicked cobbles of **Mercer Street**, the investigators arrive outside **Goldfarb's Boarding House** and **Levy's Apothecary** just as a thick, unnatural fog seals the block. Inside the locked upstairs study, the courier lies dead—not stabbed, but drained white, with twin pale marks at his throat, scattered black feathers by the window, and the silver-bound *Sefer* case missing.

Four residents and guests remain inside the cordoned block. According to the medieval *Sefer Hasidim*, one of them is an **Estrie**—a creature that wears a neighbor's face by day and hunts as a shadow-winged beast or black cat by night. Worse, steel and bullets cannot end her: if slain by ordinary means, she dissolves into darkness and rises again. Only by uncovering her identity, deciphering the *Sefer Hasidim* marginalia, and forcing **bread and salt** or **grave earth** into her mouth upon defeat can the investigators end her reign and recover the stolen relic.

### Hook to Scenario 3 (*The Tenth Man*)
Upon permanently banishing the Estrie, the investigators recover the **Silver-Bound *Sefer* Fragment** and a **Brass Synagogue Key** from her hidden nest. Tucked inside the binding is a midnight ledger listing nine names—and a warning that the remaining cultists are gathering at an abandoned study hall (*Beit Midrash*) to complete a *Minyan of the Dead*.

---

## 2. Exact Tile Layout & Room Connections

The map represents a tight Arkham city block: **Mercer Street**, an adjacent **Back Alley** leading to a small **Graveyard** plot, **Levy's Apothecary**, and **Goldfarb's Boarding House**.

### Map Diagram

```mermaid
flowchart LR
    Street["Mercer Street<br/>(Streets of Arkham: Street)"]
    Alley["Back Alley<br/>(Streets of Arkham: Alley)"]
    Grave["Old Cemetery Plot<br/>(1e Core: Graveyard)"]
    Apoth["Levy's Apothecary<br/>(Streets of Arkham: Storefront)"]
    Foyer["Boarding House Foyer<br/>(2e Core: Foyer)"]
    Parlor["Guest Parlor<br/>(Sanctum of Twilight: Parlor)"]
    Dining["Dining Room<br/>(Sanctum of Twilight: Dining Room)"]
    Kitchen["Kitchen & Pantry<br/>(2e Core: Kitchen)"]
    Hall["Inner Hallway<br/>(2e Core: Hallway)"]
    Study["Courier's Study<br/>(Sanctum of Twilight: Study)"]
    Bedroom["Guest Bedroom<br/>(Beyond the Threshold: Bedroom)"]

    Street <-->|"Open Edge"| Alley
    Street <-->|"Front Door (Explore)"| Foyer
    Street <-->|"Shop Door (Explore)"| Apoth
    Alley <-->|"Iron Gate (Explore)"| Grave
    Alley <-->|"Back Door (Locked)"| Apoth
    Foyer <-->|"Archway (Open)"| Parlor
    Foyer <-->|"Door (Explore)"| Hall
    Parlor <-->|"Double Doors (Open)"| Dining
    Dining <-->|"Swinging Door (Explore)"| Kitchen
    Hall <-->|"Locked Door (Explore/Test)"| Study
    Hall <-->|"Door (Explore)"| Bedroom
    Dining <-->|"Hall Door (Open)"| Hall
```

### Tile & Connection Table

| # | Room Name (In-Game) | Set | Tile Name | Connections | Key Features / Purpose |
|---|---|---|---|---|---|
| 1 | **Mercer Street** | Streets of Arkham | `Street` | Alley (Open), Foyer (Door), Apothecary (Door) | **Investigator Start.** Fog-choked exterior. |
| 2 | **Back Alley** | Streets of Arkham | `Alley` | Mercer Street (Open), Graveyard (Gate), Apothecary (Back Door) | Patrol route for `Mesmerized Thug`; cat ambush site. |
| 3 | **Old Cemetery Plot** | 1e Core (RN) | `Graveyard` | Back Alley (Iron Gate) | Source of **Grave Earth** (`Search_GraveEarth`). |
| 4 | **Levy's Apothecary** | Streets of Arkham | `Storefront` | Mercer Street (Door), Back Alley (Back Door) | `Person_Suspect_2` (Dr. Levy); **Rock Salt** & **Sefer Lore** (Clue-gated). |
| 5 | **Boarding House Foyer** | 2e Core | `Foyer` | Mercer Street (Door), Parlor (Open), Inner Hallway (Door) | Coat rack, guestbook clue, entry point. |
| 6 | **Guest Parlor** | Sanctum of Twilight | `Parlor` | Foyer (Open), Dining Room (Open) | `Person_Suspect_1` (Miriam Goldfarb); hearth & mirrors. |
| 7 | **Dining Room** | Sanctum of Twilight | `Dining Room` | Parlor (Open), Inner Hallway (Open), Kitchen (Door) | `Person_Suspect_3` (Clara Vance); table with half-eaten supper. |
| 8 | **Kitchen & Pantry** | 2e Core | `Kitchen` | Dining Room (Door) | Source of **Fresh Bread** & **Table Salt** -> **Bread & Salt**. |
| 9 | **Inner Hallway** | 2e Core | `Hallway` | Foyer (Door), Dining Room (Open), Study (Locked Door), Bedroom (Door) | Central choke point; flickering gaslights. |
| 10 | **Courier's Study** | Sanctum of Twilight | `Study` | Inner Hallway (Locked Door) | `Person_Victim` (Dying/Dead Courier); **Sefer Marginalia** & **Crime Scene Clues**. |
| 11 | **Guest Bedroom** | Beyond the Threshold | `Bedroom` | Inner Hallway (Door) | `Person_Suspect_4` (Rivka Thorne); hidden feather/hair nest; Estrie respawn point. |

---

## 3. Investigators & Starting Setup

### Investigator Setup
- **Starting Tile:** All investigators begin on **Mercer Street**.
- **Starting Items:** Standard investigator starting equipment, plus **1 Clue** shared among the party (representing the blood trail from Scenario 1).
- **Initial Visible Map:** Only **Mercer Street** and **Back Alley** are placed at `EventStart`. All interior doors and the Cemetery Gate have **Explore** tokens.

### Person Tokens (Suspects & Witness)

Four **Suspect** Person tokens are placed as their rooms are explored. At `EventStart`, Valkyrie secretly sets `estrie_id` to a random integer `1..4`.

| Token ID | Character Name | Role & Cover Story | Location | `estrie_id` Match |
|---|---|---|---|---|
| `Person_Suspect_1` | **Miriam Goldfarb** | Widow & landlady of the boarding house. Claims she heard scratching at the eaves. | Guest Parlor | `estrie_id == 1` |
| `Person_Suspect_2` | **Dr. Solomon Levy** | Elderly apothecary who stocks Hebrew remedies and herbs. Nervous about the fog. | Levy's Apothecary | `estrie_id == 2` |
| `Person_Suspect_3` | **Clara Vance** | Quiet seamstress lodger who keeps her shawl drawn tight over her shoulders. | Dining Room | `estrie_id == 3` |
| `Person_Suspect_4` | **Rivka Thorne** | Night nurse / midwife staying in the back room; smells faintly of iron and rain. | Guest Bedroom | `estrie_id == 4` |
| `Person_Victim` | **Ezra Klein** | The wounded courier from Scenario 1. Gasps one final clue before expiring. | Courier's Study | N/A (Witness) |

### Search, Explore, Sight & Threat Tokens

| Token ID | Type | Room | Trigger / Function |
|---|---|---|---|
| `Explore_Foyer` | Explore | Mercer Street -> Foyer | Opens Boarding House Foyer & Guest Parlor; spawns `Person_Suspect_1`. |
| `Explore_Apothecary` | Explore | Mercer Street -> Apothecary | Opens Levy's Apothecary; spawns `Person_Suspect_2`. |
| `Explore_Graveyard` | Explore | Back Alley -> Graveyard | Opens Old Cemetery Plot; spawns 1 `Blood-Drained Shade` (`Ghost`) if `round_count >= 4`. |
| `Explore_Hallway` | Explore | Foyer -> Inner Hallway | Opens Inner Hallway & Dining Room; spawns `Person_Suspect_3`. |
| `Explore_Kitchen` | Explore | Dining Room -> Kitchen | Opens Kitchen & Pantry. |
| `Explore_Study` | Explore | Inner Hallway -> Study | **Locked:** Requires **Brass Key** (from Foyer desk) OR **Strength / Agility (3)** test. Opens Study & spawns `Person_Victim`. |
| `Explore_Bedroom` | Explore | Inner Hallway -> Bedroom | Opens Guest Bedroom; spawns `Person_Suspect_4`. |
| `Search_Guestbook` | Search | Boarding House Foyer | Grants **1 Clue** + **Brass Study Key** (Observation 2). |
| `Search_ApothecaryBooks` | Search | Levy's Apothecary | **Clue-Gated (`2 Clues` or Lore 3):** Decodes *Sefer Hasidim*! Sets `lore_read = 1`. Also grants **Rock Salt** (`has_salt = 1`). |
| `Search_Pantry` | Search | Kitchen & Pantry | Grants **Fresh Bread** (`has_bread = 1`). If `has_salt == 1`, automatically crafts **Bread & Salt** (`has_bread_and_salt = 1`). |
| `Search_SaltCellar` | Search | Kitchen & Pantry | Grants **Table Salt** (`has_salt = 1`) if not already obtained from Apothecary. |
| `Search_GraveEarth` | Search | Old Cemetery Plot | **Agility/Strength (2):** Dig fresh soil from an unmarked grave. Grants **Grave Earth** (`has_grave_earth = 1`). |
| `Search_CourierBody` | Search | Courier's Study | Grants **2 Clues** + reveals the Estrie's feeding pattern (blood drained, unbound hair, no blade). |
| `Search_FeatherNest` | Search | Guest Bedroom | Observation (3): Finds bloodied black feathers & a comb; grants **1 Clue** and narrows suspicion. |
| `Sight_BlackCat` | Sight | Back Alley | Appears in Round 2. Investigating or attacking it triggers `EventCatAmbush` (can wound the Estrie!). |

---

## 4. Reskinned Monsters & Stats/Behavior

All monsters use minis/tokens strictly from the user's owned sets, with custom Valkyrie display names, flavor text, and behavior overrides.

### 1. The Estrie (Boss) — Reskinned **Wraith** (*Beyond the Threshold*)
- **Valkyrie Base:** `MonsterWraith` | **Custom Name:** `The Estrie`
- **Health:** `6 + (2 × Investigators)` (e.g., 10 HP for 2 players, 14 HP for 4 players)
- **Awareness:** 4 | **Horror:** 3 | **Evade:** 3
- **Behavior & Flavor:**
  - Moves swiftly through walls/shadows toward the investigator carrying **Bread & Salt** or the investigator with the lowest Sanity.
  - Attacks with razor-sharp nails and a suffocating shroud of unbound hair, dealing Physical Damage and draining Sanity.
- **CRITICAL MECHANIC — Immortal Respawn (`estrie_defeated_temp`):**
  - When `The Estrie` reaches 0 HP, Valkyrie checks:
    `has_bread_and_salt == 1 || has_grave_earth == 1` (held by an investigator in her space, or `can_banish_estrie == 1`).
  - **If FALSE:** She shrieks, dissolves into a scatter of black feathers and shadow, and escapes! Set `estrie_defeated_temp = 1`. At the end of the next **Mythos Phase**, she respawns at full HP in `Guest Bedroom` (or `Old Cemetery Plot`) with the message: *"Without bread and salt or grave earth to seal her mouth, the Estrie drinks the night air and rises anew!"*
  - **If TRUE:** Triggers `EventBanishEstrie` -> **Victory!**

### 2. Mesmerized Accomplices — Reskinned **Mobster** (*Streets of Arkham*) & **Cultist** (*2e Core Set*)
- **Valkyrie Base:** `MonsterMobster` | **Custom Name:** `Mesmerized Thug`
  - **Health:** 4 | **Awareness:** 3 | **Horror:** 1
  - **Behavior:** Patrols `Mercer Street` and `Back Alley` to prevent investigators from reaching `Old Cemetery Plot`. If an investigator carries **Grave Earth**, he prioritizes attacking them.
- **Valkyrie Base:** `MonsterCultist` | **Custom Name:** `Enthralled Neighbor`
  - **Health:** 2 | **Awareness:** 2 | **Horror:** 1
  - **Behavior:** Spawned if the investigators wrongly accuse an innocent suspect or linger too long in the Dining Room/Parlor. Tries to extinguish lights or block doors.

### 3. Blood-Drained Shade — Reskinned **Ghost** (*1e Core / Recurring Nightmares*) or **Thrall** (*Beyond the Threshold*)
- **Valkyrie Base:** `MonsterGhost` | **Custom Name:** `Blood-Drained Shade`
  - **Health:** 3 | **Awareness:** 3 | **Horror:** 2
  - **Behavior:** Spawns in `Old Cemetery Plot` (Round 4+) or `Courier's Study` if `Person_Victim` is ignored past Round 5. Represents the restless spirit of a previous victim.

---

## 5. Valkyrie Event & Variable Architecture

### Global Variables

| Variable Name | Type | Initial Value | Purpose |
|---|---|---|---|
| `estrie_id` | Integer | `Random(1, 4)` | Secretly determines which of the 4 suspects is the Estrie. |
| `lore_read` | Flag (0/1) | `0` | Set to `1` when investigators decode the *Sefer Hasidim* in the Apothecary/Study. |
| `estrie_wounded` | Flag (0/1) | `0` | Set to `1` if investigators wound the Black Cat / Shadow in `EventCatAmbush`. |
| `estrie_revealed` | Flag (0/1) | `0` | Set to `1` once the Estrie's human disguise is broken and `MonsterWraith` spawns. |
| `has_bread` | Flag (0/1) | `0` | Obtained from `Search_Pantry` in Kitchen. |
| `has_salt` | Flag (0/1) | `0` | Obtained from `Search_ApothecaryBooks` or `Search_SaltCellar`. |
| `has_bread_and_salt` | Flag (0/1) | `0` | Set to `1` automatically when `has_bread == 1 && has_salt == 1`. |
| `has_grave_earth` | Flag (0/1) | `0` | Obtained from `Search_GraveEarth` in `Old Cemetery Plot`. |
| `estrie_defeated_temp` | Flag (0/1) | `0` | Set to `1` if Estrie is reduced to 0 HP without a remedy; triggers Mythos respawn. |
| `estrie_banished` | Flag (0/1) | `0` | Set to `1` when Estrie is defeated with Bread & Salt or Grave Earth -> **Win**. |
| `round_count` | Integer | `0` | Incremented every Mythos phase; triggers escalations and Round 12 loss timer. |
| `wrong_accusations` | Integer | `0` | Tracks false accusations; each adds Horror or spawns an `Enthralled Neighbor`. |

---

### Start Event (`EventStart`)

1. **Randomize Culprit:** `estrie_id = Random(1, 4)`.
2. **Initialize Flags:** All flags set to `0`; `round_count = 0`.
3. **Place Initial Tiles:** `Mercer Street`, `Back Alley`.
4. **Place Initial Tokens:** `Explore_Foyer`, `Explore_Apothecary`, `Explore_Graveyard`.
5. **Narration:**
   > *"The blood trail from the ruined study hall ends here, on the slick cobbles of Mercer Street. A choking fog curls around Goldfarb's Boarding House and Levy's Apothecary. Somewhere inside, the courier who stole the silver-bound Sefer lies dead—and one of the four souls sheltered behind these shutters is not human."*

---

### Clue-Gated *Sefer Hasidim* Lore (`Search_ApothecaryBooks`)

- **Condition:** Investigator in `Levy's Apothecary` interacts with `Search_ApothecaryBooks`.
- **Gate:** Spend **2 Clues** (or pass **Lore 3** with 1 Clue).
- **Effect:** Sets `lore_read = 1` and `has_salt = 1` (if not already held).
- **Text Presented:**
  > *"Among Dr. Levy's Hebrew herbals, you uncover a dog-eared copy of the **Sefer Hasidim**, its margins annotated in fresh ink:*
  > *1. **The Shared Wound:** Strike the Estrie in her beast-form (cat or owl), and the same wound bleeds on her human flesh.*
  > *2. **The Craving:** Once wounded, she cannot resist begging for **bread and salt** from the one who struck her.*
  > *3. **The Final Seal:** Steel alone only scatters her shadow. To end an Estrie forever, you must force **bread and salt**—or **earth from a grave**—into her mouth as she falls."*

*(Note: If `has_bread == 1` already when `has_salt` is gained, Valkyrie immediately triggers `EventCraftBreadAndSalt`, setting `has_bread_and_salt = 1`.)*

---

### Dialogue Trees (Suspect Interrogation & Confrontation)

Each of the 4 suspects (`Person_Suspect_1` through `Person_Suspect_4`) shares a modular Valkyrie dialogue tree that checks `estrie_id == N`, `lore_read`, `estrie_wounded`, and `has_bread_and_salt`:

```mermaid
flowchart TD
    Talk["Talk to Suspect N"] --> CheckWound{"estrie_wounded == 1<br/>AND estrie_id == N?"}
    CheckWound -- Yes --> Tell["Suspect nurses a fresh scratch/bruise<br/>and rasps: 'Please... just a crust of<br/>bread and a pinch of salt...'"]
    CheckWound -- No --> Normal["Suspect gives alibi & reacts to<br/>the courier's murder."]
    Tell --> Choice
    Normal --> Choice

    Choice["Player Dialogue Options"] --> Opt1["Ask about the Courier / Stolen Sefer"]
    Choice --> Opt2["Inspect their hands & hair (Lore/Obs 2)<br/>[Requires lore_read == 1]"]
    Choice --> Opt3["Offer Bread & Salt<br/>[Requires has_bread_and_salt == 1]"]
    Choice --> Opt4["Accuse: 'You are the Estrie!'"]

    Opt2 -->|"estrie_id == N"| ClueMatch["You spot dried blood under their nails<br/>and unbound hair hidden beneath a scarf!"]
    Opt2 -->|"estrie_id != N"| ClueClear["Hands are ink-stained or calloused;<br/>hair is tightly bound. Likely innocent."]

    Opt3 -->|"estrie_id == N"| TrapSpring["She lunges greedily—then recoils as the<br/>warded bread & salt burns her lips!<br/>Triggers EventRevealEstrie (starts at -2 HP)!"]
    Opt3 -->|"estrie_id != N"| Polite["They thank you politely and eat.<br/>Eliminates Suspect N!"]

    Opt4 -->|"estrie_id == N"| EventReveal["Triggers EventRevealEstrie!"]
    Opt4 -->|"estrie_id != N"| WrongAccuse["wrong_accusations + 1;<br/>Investigator takes 1 Horror;<br/>spawns Enthralled Neighbor (Cultist)."]
```

- **Key Design Highlight:** Players can deduce the Estrie through **three independent paths**:
  1. **The Shared Wound Tell:** Wounding the Black Cat in `EventCatAmbush` (`estrie_wounded = 1`) makes the true Estrie beg for bread and salt when spoken to.
  2. **The *Sefer Hasidim* Inspection (`lore_read == 1`):** Inspecting hands/hair reveals the true Estrie's tell.
  3. **The Bread & Salt Test (`has_bread_and_salt == 1`):** Offering Bread & Salt to suspects safely clears innocents and forces the true Estrie to reveal herself in a weakened state (`-2 HP`!).

---

### Mythos & Round Events

At the start of each Mythos phase, `round_count` increments by 1:

| Round | Event Name | Trigger & Effect |
|---|---|---|
| **Round 1** | *The Fog Closes In* | Ambient horror; `Mesmerized Thug` (`Mobster`) spawns in `Back Alley`. |
| **Round 2** | *Eyes in the Alley* | Places `Sight_BlackCat` in `Back Alley`. Interacting triggers `EventCatAmbush`: **Agility (2)** or **Combat (2)** to strike the monstrous black cat. On success, sets `estrie_wounded = 1`! |
| **Round 3** | *The Courier's Last Breath* | If `Courier's Study` has not been explored, `Person_Victim` dies and spawns a `Blood-Drained Shade` (`Ghost`). |
| **Round 4** | *Disturbed Soil* | If `Old Cemetery Plot` is explored, a `Blood-Drained Shade` (`Ghost`) rises near the graves. |
| **Round 6** | *Unbound Hair* | If `estrie_revealed == 0`, the Estrie strikes from the shadows—all investigators in rooms without another investigator take **1 Horror** and **1 Damage**, and `estrie_revealed` triggers if she has already been wounded (`estrie_wounded == 1`). |
| **Any Round (Mythos)** | *The Unsealed Mouth (Respawn)* | **Condition:** `estrie_defeated_temp == 1 && estrie_banished == 0`. Respawns `The Estrie` (`Wraith`) at full HP in `Guest Bedroom` (or `Old Cemetery Plot`), resets `estrie_defeated_temp = 0`. |
| **Round 8+** | *Prey of the Night* | Spawns 1 `Enthralled Neighbor` (`Cultist`) on `Mercer Street` every 2 rounds if `estrie_banished == 0`. |
| **Round 12** | *Midnight's Toll (Loss)* | If `estrie_banished == 0`, the Estrie completes her blood-feeding and escapes with the *Sefer* into the Arkham night -> triggers `EventDefeat`. |

---

### Win & Loss Conditions

#### Victory (`EventVictory`)
- **Trigger:** `The Estrie` (`MonsterWraith`) is reduced to **0 HP** while at least one investigator in her space (or adjacent if thrown) has `has_bread_and_salt == 1` **OR** `has_grave_earth == 1`.
- **Final Choice Dialog:**
  - Option A *(if `has_bread_and_salt == 1`)*: *"Force the Bread and Salt between her fangs."*
  - Option B *(if `has_grave_earth == 1`)*: *"Pack her open mouth with Grave Earth."*
- **Resolution:**
  - Sets `estrie_banished = 1`.
  - The Estrie's form crumbles into dry ash and windblown feathers; her stolen **Silver-Bound *Sefer* Fragment** and a **Brass Synagogue Key** clatter to the floorboards.
  - **Campaign Reward:** Investigators carry the **Silver-Bound *Sefer* Fragment** and **Brass Synagogue Key** into **Scenario 3 (*The Tenth Man*)**.

#### Defeat (`EventDefeat`)
- **Trigger 1:** All investigators are eliminated (0 Sanity or 0 Health).
- **Trigger 2:** `round_count >= 12` and `estrie_banished == 0`.
- **Resolution:** The fog lifts at dawn, revealing an empty boarding house—and the *Sefer* is gone, carried toward the midnight study hall by unseen hands.
