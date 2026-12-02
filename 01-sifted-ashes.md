# Scenario 1: Sifted Ashes
**Campaign:** *The Unsealed* (Scenario 1 of 4)  
**Folklore Basis:** Babylonian Talmud (*Berakhot* 6a, *Berakhot* 3a, *Pesachim* 112b) — *Shedim* dwelling in ruins (*churvot*), invisible to mortal eyes until sifted ashes (*efer menupah*) are scattered to reveal their rooster-clawed footprints (*k'raglei d'tarnegola*).  
**Recommended Investigators:** 2–4  
**Estimated Playtime:** 60–90 minutes  
**Required Sets (Strictly Owned Only):**
- *Mansions of Madness 2e Core Set*
- *Beyond the Threshold*
- *Sanctum of Twilight*
- *Streets of Arkham* (Monsters: Ghost)
- *Call of the Wild* (via *Suppressed Memories* / 1e: Old Orchard tile, Dark Druid monster)

---

## 1. Story & Campaign Hook

### Background & Premise
On the overgrown western edge of Arkham stands the **Old Kessler Estate**, centered around a crumbling 19th-century stone *Beth HaMidrash* (House of Study) abandoned after a fire in 1894. Local folklore warns never to enter the ruins alone—not merely for fear of collapsing timber, but because *Shedim* (unseen spirits of ruin and shadow) nest in desolate places (*Berakhot* 3a).

Two nights ago, **Dr. Avraham Margolis**, a Miskatonic University scholar of Semitic manuscripts, discovered a sealed subterranean *Genizah* (sacred manuscript repository) beneath the ruined study hall. Before he could catalog its contents, a renegade esoteric cabal calling themselves **The Order of the Hollow Clay**—led by **Malachi Thorne**—ambushed the site. They shattered the Genizah's protective clay ward, stole an ancient **Brass Mezuzah-Reliquary** containing a fragment of the *Shem HaMephorash* (the Divine Name), and fled into Arkham.

By breaking the Genizah's boundary seal, the cultists unleashed the *Shedim* bound within the ruins. Dr. Margolis has vanished, and his wounded assistant, **Shmuel "Sam" Weiss**, barely escaped to the front gate with a satchel of **sifted hearth-ash** and an urgent plea for help.

### Overarching Campaign Trail (Scenarios 1 → 4)
This scenario establishes the core mystery and physical trail for the 4-part campaign:
1. **The Cult & The Relic:** Investigators discover the **Shattered Clay Seal** and a **Torn Apothecary Manifest** in the looted Genizah, revealing that Thorne's accomplices fled to **314 Crane Street (Kessler's Apothecary & Boarding House)** in Arkham's Merchant District—leading directly into **Scenario 2: *Bread and Salt*** (where the stolen relic awakens/attracts an *Estrie*).
2. **The Larger Conspiracy:** Notes in the Genizah reveal Thorne is assembling three components to animate a vessel of clay (*Golem*): the **Shem-Fragment** (stolen here), a **Blood-Bound Vessel** (Scenario 2), and the **Ketubah / Divine Name** kept in a midnight study hall (Scenario 3: *The Tenth Man*), culminating in Scenario 4.
3. **Campaign Carryover Variables:**
   - `campaign_seal_recovered` (`0` or `1`): Whether investigators recovered the **Shattered Clay Seal** before escaping.
   - `campaign_weiss_saved` (`0` or `1`): Whether **Shmuel Weiss** survived to share his translation notes in Scenario 2.

---

## 2. Exact Tile Layout

All 9 tiles are from strictly owned sets, with **zero double-sided conflicts** (no two rooms use opposite sides of the same physical cardboard tile) and **zero *Forbidden Alchemy* components**.

### Tile Manifest
| # | Tile Name | Set | Size | In-Scenario Role | Reverse Side (Unused) |
|---|---|---|---|---|---|
| 1 | **Front Yard** | 2e Core Set | Large (L) | Overgrown Estate Approach *(Start)* | Foyer |
| 2 | **Clearing 1** | Sanctum of Twilight | Small (S) | Fallen Boundary Wall | Verdant Chamber |
| 3 | **Old Orchard** | Call of the Wild | Medium (M) | The Withered Orchard | Cave Entrance |
| 4 | **Entryway + Garden** | 2e Core Set | Medium (M) | Collapsed Vestibule & Courtyard | Study + Library |
| 5 | **Dining Room + Kitchen** | 2e Core Set | Medium (M) | Cold Hearth & Caretaker's Quarters | Graveyard |
| 6 | **Storage Shed** | Beyond the Threshold | Small (S) | Lime & Tool Shed | Attic Storage |
| 7 | **Chapel** | 2e Core Set | Medium (M) | Ruined *Beth HaMidrash* (Study Hall) | Attic Loft / Stairs |
| 8 | **Basement Landing** | Beyond the Threshold | Medium (M) | Genizah Antechamber *(Hidden)* | Basement Storage |
| 9 | **Altar Chamber** | Sanctum of Twilight | Small (S) | The Shattered Genizah *(Locked Vault)* | Shrine |

### Room Connections & Map Topology
```text
                  [6. Storage Shed (BtT)]
                            | (Door)
[1. Front Yard (Core)] --- [4. Entryway + Garden (Core)] --- [5. Dining Room + Kitchen (Core)]
         |                            | (Double Doors)
  (Broken Wall)                       v
[2. Clearing 1 (SoT)]      [7. Chapel / Beth HaMidrash (Core)]
         |                            | (Hidden Trapdoor — revealed when ashes_active == 1)
  (Overgrown Path)                    v
[3. Old Orchard (CotW)]    [8. Basement Landing (BtT)]
                                      | (Sealed Stone Door — UI Ward Puzzle)
                                      v
                           [9. Altar Chamber / Genizah (SoT)]
```

- **Exterior Cluster:** `Front Yard` ↔ `Clearing 1` ↔ `Old Orchard`; `Front Yard` ↔ `Entryway + Garden`.
- **Ground Floor Interior:** `Entryway + Garden` ↔ `Dining Room + Kitchen`; `Entryway + Garden` ↔ `Storage Shed`; `Entryway + Garden` ↔ `Chapel`.
- **Subterranean Cluster (Hidden until Act 2):** `Chapel` ↔ *(Trapdoor)* ↔ `Basement Landing` ↔ *(Sealed Stone Door)* ↔ `Altar Chamber`.

---

## 3. Investigators & Starting Setup

### Recommended Investigators
- **Harvey Walters** or **Agatha Crane** (Lore/Observation for deciphering *Gemara* & Genizah wards).
- **ashcan Pete** or **Rita Young** (Agility/Mobility for navigating ruins and escaping *Shedim* ambushes).
- **Tommy Muldoon** or **Zoey Samaras** (Will/Combat for holding off *Rav-Mazik* once revealed).

### Starting Setup & Items
- **Placement:** All investigators start in **Front Yard** (`tile_front_yard`).
- **Starting Inventory (Distributed by Players):**
  - **Sifted Ash Pouch** *(Custom Starting Item / UI Action)*: Starts with **3 Ash Charges** (`ashes_charges = 3`). Used to scatter ash and reveal *Shedim* and their rooster tracks.
  - **Lantern** (Common Item — *2e Core*) or **Bullseye Lantern** (*Beyond the Threshold*).
  - **Dr. Margolis's Telegram** *(Story Clue Item)*: Warns of "unseen things in the *churvah*" and references *Berakhot* 6a.

### Initial Tokens on Board
| Token Type | Location | Valkyrie ID | Purpose / Contents |
|---|---|---|---|
| **Person** | Front Yard | `token_person_weiss` | **Shmuel "Sam" Weiss** (wounded assistant; explains the Ash Pouch & cultists). |
| **Explore** | Entryway + Garden | `token_explore_vestibule` | Unlocks **Dining Room + Kitchen**, **Storage Shed**, and **Chapel** interiors. |
| **Explore** | Clearing 1 | `token_explore_wall` | Unlocks **Old Orchard**; shows cultist bootprints & wagon ruts. |
| **Search** | Front Yard | `token_search_satchel` | Dropped cultist strap & **1 Clue** + **Fine Ash** (`+1` charge if inspected). |
| **Search** | Dining Room + Kitchen | `token_search_hearth` | **The Cold Hearth** — repeatable interaction to replenish `ashes_charges` to `3`! |
| **Search** | Storage Shed | `token_search_shed` | Yields **Crowbar** (or **Axe**) + **Salt & Chalk** (1/game ward against Horror). |
| **Search** | Old Orchard | `token_search_orchard` | **Dr. Margolis's Field Notes** (contains the 3-part Hebrew/Gemara ward key for the Genizah door!). |
| **Search** | Chapel | `token_search_pulpit` | **Hidden Trapdoor** — *cannot be opened* until `ashes_active == 1` reveals the rooster tracks leading under the *Bimah* (pulpit). |
| **Threat** | Old Orchard | `token_threat_roost` | Spawns an unseen **Shed (Ghost)** if players linger without ash. |
| **Threat** | Chapel | `token_threat_shrine` | Spawns **2 Shedim** when the *Beth HaMidrash* is entered. |

---

## 4. Reskinned Monsters & Stats/Behavior

All monsters use **strictly owned miniatures** (*Streets of Arkham*, *Beyond the Threshold*, *Call of the Wild*) and interact dynamically with the `ashes_active` global flag.

### 1. Unseen Shed (*Ghost* — *Streets of Arkham*)
- **Lore Flavor:** Minor *Shedim* (*Mazikim*) of the ruins—invisible, mocking spirits that leave rooster tracks in sifted ash.
- **Stats:** Awareness `3` | Horror `2` | Health `4` | Brawn `2` | Speed `2` | **Phasing (P)**.
- **Ash Mechanic (`ashes_active`):**
  - **While `ashes_active == 0` (Hidden):** Whenever an investigator attacks an Unseen Shed, Valkyrie's combat dialogue notes *"Your blow passes through empty air—you cannot see where it stands!"* Reduce damage dealt to `0` (or require a `Lore (-2)` check just to land 1 damage) and add **+1 Horror** on missed attacks.
  - **While `ashes_active == 1` (Revealed in Ash):** Rooster-clawed tracks appear beneath it! Takes **full normal damage** from all attacks and loses its ambush bonus during the Mythos phase.

### 2. Ruin-Possessed Thrall (*Thrall* — *Beyond the Threshold*)
- **Lore Flavor:** A cultist lackey or stray trespasser whose mind was hollowed out by the *Shedim* when the Genizah broke.
- **Stats:** Awareness `2` | Horror `1` | Health `5` | Brawn `3` | Speed `2`.
- **Behavior:** Moves toward the nearest investigator in the interior; attempts to block access to the **Cold Hearth** (`Dining Room + Kitchen`) so investigators cannot easily replenish their Ash Pouch.

### 3. Rav-Mazik, Lord of the Ruin (*Dark Druid* — *Call of the Wild* / *Suppressed Memories*)
- **Lore Flavor:** The ancient *Shed* elder that had been bound beneath the *Beth HaMidrash* for centuries—tall, gaunt, wrapped in ash-stained prayer shawls, with taloned rooster feet.
- **Stats (Elite / Boss):** Awareness `4` | Horror `3` | Health `9` (scales `+2` per investigator above 2) | Brawn `3` | Speed `2` | **Spellcaster**.
- **Special Abilities:**
  - **Veil of the Ruin:** Immune to all damage while `ashes_active == 0`. Investigators must scatter sifted ashes (`ashes_active == 1`) before damaging or banishing him.
  - **Scatter the Dust (Mythos Ability):** Once per round if `ashes_active == 1` and Rav-Mazik is in the same space as an investigator, he forces an **Agility (`-1`)** test; on failure, he kicks up a whirlwind that decrements `ashes_timer` by `1` immediately.

---

## 5. Valkyrie Event & Variable Architecture

### Global Variables (Initialized in `EventStart`)
| Variable | Type | Initial Value | Purpose |
|---|---|---|---|
| `ashes_active` | Int (Bool) | `0` | `1` when sifted ashes are currently revealing tracks/Shedim. |
| `ashes_charges` | Int | `3` | Remaining uses in the Ash Pouch (max `3`). |
| `ashes_timer` | Int | `0` | Rounds remaining before drafts scatter the ash (set to `2` on use). |
| `tracks_found` | Int (Bool) | `0` | `1` once investigators inspect the Chapel pulpit while `ashes_active == 1`. |
| `notes_found` | Int (Bool) | `0` | `1` once Dr. Margolis's Field Notes are recovered from the Old Orchard. |
| `genizah_unlocked` | Int (Bool) | `0` | `1` after solving the Custom UI Stone Ward Puzzle on the Basement Landing. |
| `elder_banished` | Int (Bool) | `0` | `1` when Rav-Mazik (*Dark Druid*) is defeated. |
| `campaign_seal_recovered` | Int (Bool) | `0` | `1` when the Shattered Clay Seal & Manifest are claimed in Altar Chamber. |
| `campaign_weiss_saved` | Int (Bool) | `1` | Set to `0` if Weiss dies or is abandoned in a late-round Mythos event. |
| `round_count` | Int | `0` | Tracks elapsed rounds for Mythos escalation (soft timer at Round 10). |

---

### Persistent Custom UI: The Ash Pouch Button
In Valkyrie, create a **Persistent UI Button** (`ui_scatter_ashes`) anchored in the corner during the Investigator Phase:
- **Label:** `"Scatter Sifted Ash (" + ashes_charges + "/3)"`
- **Condition:** `ashes_charges > 0 && ashes_active == 0`
- **On Click (`EventScatterAshes`):**
  1. Decrements `ashes_charges` by `1`.
  2. Sets `ashes_active = 1` and `ashes_timer = 2`.
  3. Displays flavor text: *"You cast a fine arc of sifted hearth-ash across the flagstones. Instantly, three-toed rooster tracks—כרגלי דתרנגולא—print themselves into the gray dust, circling toward the unseen shapes in the dark!"*
  4. **Triggers:** If an investigator is currently in `Chapel` and `tracks_found == 0`, immediately highlights `token_search_pulpit` as interactable.

---

### Key Events & Triggers

#### A. Start Event (`EventStart`)
- **Triggers:** Game Start.
- **Actions:**
  - Initialize all variables above.
  - Place `Front Yard` tile, `token_person_weiss`, `token_search_satchel`, and `token_explore_vestibule` / `token_explore_wall`.
  - Show intro narration: Shmuel Weiss thrusts the **Sifted Ash Pouch** into the lead investigator's hands, gasping that Thorne's men broke the Genizah seal and *"the unseen ones with rooster feet"* took Dr. Margolis.

#### B. Dialogue Tree: Shmuel Weiss (`token_person_weiss`)
- **Node 1 (Initial):** *"Don't step into the study hall blind! The Talmud warns us—Shedim fill the ruins like dust. Scatter the ash first, or you'll swing at shadows."*
  - **Option A:** *"What did the cultists take?"* → Reveals they took a **Brass Mezuzah-Reliquary** and argued about **"Crane Street"** before fleeing.
  - **Option B:** *"Where is Dr. Margolis?"* → Reveals he went toward the **Old Orchard** to hide his cipher notes before the attack (`notes_found` hint).
  - **Option C:** *"Where can we get more ash?"* → Points to the **Cold Hearth** in the **Dining Room + Kitchen** (`token_search_hearth`).

#### C. Explore & Search Events
- **`EventExploreChapel`:** Places `Chapel` tile and `token_search_pulpit` + `token_threat_shrine` (spawns 2x Unseen Shed).
- **`EventInspectPulpit` (`token_search_pulpit`):**
  - **Branch 1 (`ashes_active == 0`):** *"The wooden pulpit sits heavy and silent over dusty flagstones. Without light or ash to trace what walks here, you find nothing out of place."* (No progress; prompts player to use Ash Pouch).
  - **Branch 2 (`ashes_active == 1`):** *"Rooster tracks in the fresh ash converge directly beneath the overturned Bimah! Prying up the loose planks reveals a narrow stone stair descending into darkness."*
    - Sets `tracks_found = 1`.
    - Places `Basement Landing` tile (`Beyond the Threshold`) and `token_explore_genizah_door`.
- **`EventReplenishAsh` (`token_search_hearth` in Kitchen):**
  - **Condition:** `ashes_charges < 3`.
  - **Action:** Investigator spends 1 action (Agility or Observation check; automatic success, `1` Horror on fail from Ash-Wisp) to scoop fresh sifted ash from the cold kiln, setting `ashes_charges = 3`.
- **`EventOrchardNotes` (`token_search_orchard`):**
  - **Action:** Grants **Dr. Margolis's Field Notes** and sets `notes_found = 1`.
  - **Text:** *"Margolis's margin notes record the three-word Hebrew/Gemara ward carved into the Genizah lintel: **BERAKHOT** (Blessing) — **EFER** (Ash) — **CHOTAM** (Seal)."*

---

### Custom UI Puzzle: The Genizah Stone Ward (`EventGenizahPuzzle`)
Triggered when an investigator inspects the sealed stone door on `Basement Landing` (`token_explore_genizah_door`).
- **Mechanism:** A 3-Dial Valkyrie Custom UI Panel (`dial_1`, `dial_2`, `dial_3`, each cycling `1..4` with `<-` / `->` buttons and a **Press Seal** submit button).
- **The 3 Dials & Options:**
  - **Dial 1 (Source):** `1: Berakhot` | `2: Gittin` | `3: Shabbat` | `4: Yoma` *(Correct: `1`)*
  - **Dial 2 (Medium):** `1: Salt` | `2: Ash` | `3: Water` | `4: Clay` *(Correct: `2`)*
  - **Dial 3 (Binding):** `1: Thread` | `2: Iron` | `3: Seal` | `4: Flame` *(Correct: `3`)*
- **Lore Shortcut:** If `notes_found == 1`, the UI header displays Margolis's hint: *"Blessing — Ash — Seal."* Without `notes_found`, investigators can still deduce it from the *Berakhot* 6a telegram + scenario lore, or force the door with **Strength (`-2`)** at the cost of **2 Damage** and **1 Horror**.
- **On Success (`dial_1 == 1 && dial_2 == 2 && dial_3 == 3`):**
  - Sets `genizah_unlocked = 1`.
  - Places `Altar Chamber` tile (`Sanctum of Twilight`).
  - Spawns **Rav-Mazik, Lord of the Ruin** (`Dark Druid`) + `token_search_genizah_relics`.

---

### Mythos & Round Events (`EventMythosTick`)
Triggered at the start of every Mythos Phase:
1. **Increment `round_count` (+1).**
2. **Ash Timer Decay:**
   - If `ashes_active == 1`: decrement `ashes_timer` by `1`.
   - If `ashes_timer == 0`: set `ashes_active = 0` and display: *"A chill draft sweeps through the shattered roof, scattering the sifted ash. The rooster tracks vanish—the Shedim are unseen once more!"*
3. **Escalating Ruin Events (Random/Round-Gated):**
   - **Rounds 2–5:** *Scratching in the Plaster* — Investigator with lowest Observation tests **Observation (`-1`)** or takes **1 Horror** as invisible talons scrape behind them (`+1` Horror if `ashes_active == 0`).
   - **Round 4:** *Ambush from the Orchard* — Spawns 1x **Ruin-Possessed Thrall** in `Entryway + Garden`.
   - **Round 7:** *The Unseen Choir* — Every investigator in a room without `ashes_active == 1` tests **Will (`-1`)** or suffers **1 Horror** and becomes *Dazed*.
   - **Round 10 (Soft Collapse Warning):** *The Ruins Groan* — Timber begins to give way; if `elder_banished == 0`, Rav-Mazik heals `2` Health and threatens `token_person_weiss` (`campaign_weiss_saved = 0` at Round 12 if not resolved).

---

### Win & Loss Conditions
- **Victory Condition (`EventVictory`):**
  - Requires **both**:
    1. `elder_banished == 1` (Rav-Mazik defeated while `ashes_active == 1`), **AND**
    2. `campaign_seal_recovered == 1` (investigators inspect `token_search_genizah_relics` in `Altar Chamber` to recover the **Shattered Clay Seal** and the **Torn Apothecary Manifest** reading *"314 Crane St — Kessler's Apothecary"*).
  - **Ending Narration:** With Rav-Mazik banished back into the dust and the Genizah's broken seal secured, the ruins fall silent. The manifest in your hands points into the heart of Arkham's Merchant District—where Thorne's accomplice fled with the stolen Mezuzah-Reliquary, and where something far hungrier than a *Shed* awaits (*Scenario 2: Bread and Salt*).
- **Defeat Conditions (`EventDefeat`):**
  - Any investigator is **Eliminated** (standard MoM 2e rule: 1 round to win after first elimination, then defeat), **OR**
  - All investigators are **Insane/Unconscious**, **OR**
  - `round_count >= 14` (the ruined *Beth HaMidrash* collapses completely, burying the Genizah and sealing the cult's trail).
