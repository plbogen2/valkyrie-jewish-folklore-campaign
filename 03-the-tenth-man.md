# Scenario 3: The Tenth Man

**Campaign:** *Shadows of the Sages* (Jewish Folklore Campaign for *Mansions of Madness: Second Edition* / Valkyrie)  
**Position in Campaign:** Scenario 3 of 4  
**Folklore Basis:** *Ma'aseh Buch* & Hasidic lore of the **Minyan of the Dead** (*Minyan shel Metim*) — nine shrouded corpses/spirits standing in silent midnight prayer in an abandoned synagogue, waiting for a tenth living Jew to complete the quorum and release (or bind) them.  
**Estimated Playtime:** 75–105 minutes  
**Recommended Investigators:** 2–4  

---

## 0. Owned-Set Asset Compliance Checklist

Every physical tile, monster, and token in this scenario is strictly drawn from the user's owned sets:
- **2e Core Set:** `Street 1` / `Alley` tiles, **Ghost** monsters, Investigator/Search/Explore/Darkness/Fire/Barricade/Person tokens.
- **Streets of Arkham (2e):** `Foyer` (Medium Square; back: `Front Street`), `Research Library` (Small; back: `Street Corner`), `Library Archive` (Small; back: `Sewer`).
- **Sanctum of Twilight (2e):** `Lodge Sanctum` / `Ceremonial Chamber` (Medium Square).
- **Horrific Journeys (2e):** **Dimensional Shambler** (reskinned as *Malakh ha-Mavet*, the Angel of Death).
- **1e Core Set (Recurring Nightmares):** `Chapel` (Medium Square; back: `Attic Loft + Attic Stairs`), `Crypt` (Small; back: `Hallway 1`), **Zombie** (×4), **Witch** (×2).
- **Forbidden Alchemy:** **NONE USED** (0 tiles, 0 monsters).
- **Double-Sided Tile Safety:** No two faces of the same physical double-sided tile are used simultaneously.

---

## 1. Story & Campaign Hook

### Recap from Scenarios 1 & 2
In **Scenario 1 (*Sifted Ashes*)**, investigators uncovered Shedim rooster-tracks in a ruined study and traced a stolen occult commission to Arkham's underground. In **Scenario 2 (*Bread and Salt*)**, after stopping the Estrie, they learned that the patron behind the conspiracy is seeking **the Shamir**—and that the only counter-measure capable of binding **Ashmedai, King of the Shedim**, is an ancient **Ketubah of the Divine Name** (*Shem ha-Meforash* binding scroll) hidden inside Arkham's shuttered **Beit Midrash Ha-Yeshanah** (Old Study Hall).

### Scenario 3 Premise
It is **11:45 PM**. The old brick synagogue on Riverfront Lane has been padlocked since 1919, when its last congregation vanished during a winter plague. Yet neighbors report faint chanting behind the boarded stained glass every midnight. The investigators break in through the side alley to recover the **Ketubah of the Divine Name** from the **Aron Kodesh (Torah Ark)** before the midnight bell tolls.

Inside, they do not find an empty sanctuary. Nine tall, motionless figures wrapped in moth-eaten *tallitot* (prayer shawls) stand in silent prayer around the central *Bimah*—**nine members of a dead Minyan**, awaiting a tenth living soul. As the minutes tick toward *Chatzot* (midnight), the sanctuary's *Yahrzeit* lights die one by one, the iron-bound doors slam shut, and the silent figures begin to turn their hooded heads.

### Campaign Hook to Scenario 4 (*The Lead Coffer*)
Recovering the **Ketubah of the Divine Name** (`has_divine_name = true`) arms the investigators with the sacred binding formula required in Scenario 4 to confront the impersonated patron and contain Ashmedai when the lead coffer is opened.

---

## 2. Exact Tile Layout & Room Connections

### Tile Manifest (7 Tiles Total)

| # | In-Game Location Name | Physical Tile Name | Expansion Set | Size | Back Side (Unused) |
|---|---|---|---|---|---|
| 1 | **Cobblestone Alley** | `Street 1` (or `Alley`) | 2e Core Set | Small | *(opposite street side)* |
| 2 | **Synagogue Vestibule** | `Foyer` | Streets of Arkham | Medium Square | `Front Street` |
| 3 | **Main Sanctuary (Prayer Hall)** | `Chapel` | 1e Core (Recurring Nightmares) | Medium Square | `Attic Loft + Attic Stairs` |
| 4 | **Beit Midrash (Study Alcove)** | `Research Library` | Streets of Arkham | Small | `Street Corner` |
| 5 | **Rabbi's Genizah (Archive)** | `Library Archive` | Streets of Arkham | Small | `Sewer` |
| 6 | **Hidden Inner Sanctum (Choir/Ba'al Shem Loft)** | `Lodge Sanctum` | Sanctum of Twilight | Medium Square | *(opposite lodge side)* |
| 7 | **Subterranean Burial Vault** | `Crypt` | 1e Core (Recurring Nightmares) | Small | `Hallway 1` |

### Spatial Map & Connections

```
                  [6. Hidden Inner Sanctum (Lodge Sanctum)]
                                    | (Secret Panel behind Ark)
                                    |
[4. Beit Midrash] ---- [3. Main Sanctuary (Chapel)] ---- [5. Rabbi's Genizah]
(Research Library)       |  (9 Silent Person Tokens)      (Library Archive)
                         |  (Bimah + Torah Ark)
                         |
                 [Trapdoor under Bimah]
                         |
                  [7. Subterranean Vault]
                          (Crypt)

                         | (Double Sanctuary Doors)
                         |
               [2. Synagogue Vestibule]
                        (Foyer)
                         | (Iron-Bound Street Door - Locks at Round 4!)
                         |
                [1. Cobblestone Alley]
                   (Street 1 - Start)
```

- **Starting Area:** `Cobblestone Alley` (`Street 1`, 2e Core Set).
- **Primary Route:** `Cobblestone Alley` → `Synagogue Vestibule` (`Foyer`) → `Main Sanctuary` (`Chapel`).
- **Side Rooms off Main Sanctuary:**
  - West Door → `Beit Midrash` (`Research Library`).
  - East Door (Locked initially) → `Rabbi's Genizah` (`Library Archive`).
  - Rear Secret Panel (revealed after inspecting the Torah Ark or finding the *Ma'aseh Buch* note) → `Hidden Inner Sanctum` (`Lodge Sanctum`).
  - Floor Trapdoor beneath the Bimah (revealed by Search/Explore) → `Subterranean Burial Vault` (`Crypt`).
- **Alternate Escape Route:** A rusted iron coal-chute / alley grate in `Subterranean Burial Vault` (`Crypt`) can be pried open (`Strength` or `Crowbar` / `Silver Yad`) to escape directly back to `Cobblestone Alley` if `exits_locked == true`.

---

## 3. Investigators & Starting Setup

### Investigator Setup
- **Starting Tile:** All investigators begin in `Cobblestone Alley` (`Street 1`).
- **Starting Items:**
  - Each investigator begins with standard starting equipment (at least 1 light source such as **Lantern** or **Flashlight**, plus 1 **Yahrzeit Candle** Unique Item given to the lead investigator).
  - If continuing from Scenario 2, carry over any relevant campaign boon (e.g., *Weathered Ma'aseh Buch* or *Protective Salt Pouch*, granting +1 Lore on folklore checks).

### Initial Board Tokens
- **Explore Tokens (5):**
  1. `explore_vestibule`: Iron-bound front door (`Cobblestone Alley` → `Synagogue Vestibule`).
  2. `explore_sanctuary`: Double oak doors (`Synagogue Vestibule` → `Main Sanctuary`).
  3. `explore_beit_midrash`: West archway (`Main Sanctuary` → `Beit Midrash`).
  4. `explore_genizah`: Locked brass-plated door (`Main Sanctuary` → `Rabbi's Genizah`).
  5. `explore_crypt`: Floor trapdoor beneath the Bimah (`Main Sanctuary` → `Subterranean Burial Vault`, spawns after `bimah_searched == true`).
- **Person Tokens (9 — The Silent Minyan):**
  - `person_minyan_1` through `person_minyan_9` placed in `Main Sanctuary` (`Chapel`) in two facing rows of tallit-draped figures around the central Bimah.
  - **Special Rule:** At scenario start, these 9 tokens are **silent and non-hostile**. They do not move or block movement, and they cannot be attacked while still Person tokens.
- **Search / Interact Tokens:**
  - `search_vestibule_bench`: Donation box & *tzedakah* ledger in `Synagogue Vestibule`.
  - `search_bimah`: Central reading lectern (`Bimah`) in `Main Sanctuary` (holds a Torah scroll fragment + reveals the Crypt trapdoor).
  - `search_ark`: **Aron Kodesh (Torah Ark)** on the east/north wall of `Main Sanctuary` (triggers the custom Valkyrie Code/Rune puzzle).
  - `search_beit_midrash`: Stacked *Talmud* & *Ma'aseh Buch* folios in `Beit Midrash` (Clue 1 for the Ark + Liturgical Response).
  - `search_genizah`: Sealed cedar chest in `Rabbi's Genizah` (Clue 2 for the Ark + **Silver Yad** Unique Item).
  - `search_crypt_shroud`: Stone sarcophagus / genizah pit in `Subterranean Burial Vault` (Clue 3 for the Ark + **Tenth Tallit** Unique Item).
  - `search_inner_sanctum`: Apostate *Ba'al Shem* altar in `Hidden Inner Sanctum` (reveals why the Minyan is bound and grants a ritual disruption option).
- **Threat / Sight / Darkness Tokens:**
  - Placed dynamically by Round-Timer events (see Section 5).

---

## 4. Reskinned Monsters & Stats / Behavior

All monsters use standard *Mansions of Madness 2e* / Valkyrie stats and minis from the user's owned sets, with thematic reskinning and custom Valkyrie event text:

| Folklore Entity | Base Monster (Set) | Qty | Role & Behavior |
|---|---|---|---|
| **Minyan Shade** | **Ghost** (2e Core Set) | Up to 4 | **Incorporeal Mourner.** Spawns when `person_minyan_1..2` or `6..7` awaken. Ignores walls/doors; targets the investigator carrying the **Silver Yad** or **Ketubah**. Attacks deal **Horror** (chilling touch of the grave). |
| **Shrouded Corpse** | **Zombie** (1e Core / Recurring Nightmares) | Up to 4 | **Risen Congregant.** Spawns when `person_minyan_3..5` or `8..9` awaken. Heavy, relentless physical blockers in `Main Sanctuary` and `Synagogue Vestibule`. |
| **The Apostate Cantor** | **Witch** (1e Core / Recurring Nightmares) | 1–2 | **Corrupted Shaliach Tzibbur.** Spawns at Round 4 (or in `Hidden Inner Sanctum`). Casts *Pulsa di'Nura* (cursed chant) from range, forcing **Lore/Will** checks and extinguishing light sources. |
| **Malakh ha-Mavet (Angel of Death)** | **Dimensional Shambler** (Horrific Journeys) | 1 | **Apex Midnight Pursuer.** Spawns at Round 6 (*Chatzot* / Midnight) or if the Torah Ark is forced open without the code. Uses the Dimensional Shambler's rift/vanish mechanic—reskinned as **Marked for the Tenth Seat** (drags an investigator out of reality into the *Limbo of the Tenth Seat* unless they pass an **Agility/Will** evade check). |

---

## 5. Valkyrie Event & Variable Architecture

### A. Global Variables & Flags

| Variable Name | Type | Initial | Purpose |
|---|---|---|---|
| `round_count` | Numeric | `0` | Incremented every Mythos Phase; drives the Midnight Escalation timer. |
| `lights_extinguished` | Numeric | `0` | Tracks `0..3` sanctuary lights failing (Rounds 2, 4, 6). |
| `exits_locked` | Boolean | `false` | Set `true` at Round 4 when the Vestibule street door slams shut. |
| `minyan_awakened` | Numeric | `0` | Counts how many of the 9 silent Person tokens have flipped hostile (`0..9`). |
| `minyan_calmed` | Numeric | `0` | Counts how many figures were calmed via Dialogue (`0..3`), delaying their flip. |
| `ark_clues` | Numeric | `0` | Tracks clues gathered from `Beit Midrash`, `Rabbi's Genizah`, and `Crypt` (`0..3`). |
| `has_silver_yad` | Boolean | `false` | Required (or avoids damage) when touching the Torah Ark. |
| `has_tenth_tallit` | Boolean | `false` | Grants protection against *Malakh ha-Mavet* / allows masquerading as the Tenth Man. |
| `ark_unlocked` | Boolean | `false` | Set `true` when the Valkyrie Torah Ark Code Puzzle is solved. |
| `has_divine_name` | Boolean | `false` | **Campaign Key Flag:** Set `true` upon taking the **Ketubah of the Divine Name**. |
| `angel_spawned` | Boolean | `false` | Tracks whether *Malakh ha-Mavet* (Dimensional Shambler) is on the board. |
| `tenth_man_claimed` | Boolean | `false` | Defeat/escalation flag if an investigator is lost to the Tenth Seat at Midnight. |

### B. Start Event (`Event_Start`)
- **Trigger:** Scenario Start.
- **Actions:**
  1. Reveal `Cobblestone Alley` (`Street 1`) and place investigators.
  2. Display atmospheric intro: *"11:45 PM. The padlock on the old synagogue hangs open, already snapped. Inside, faint Hebrew chanting rises and falls—nine voices, never a tenth."*
  3. Initialize all global variables (`round_count = 0`, `lights_extinguished = 0`, `exits_locked = false`, `has_divine_name = false`).
  4. Spawn `explore_vestibule` on the front door.

### C. Explore & Search Events
- **`Event_Explore_Sanctuary`:** Reveals `Chapel` (`Main Sanctuary`), spawns `person_minyan_1`–`person_minyan_9`, `search_bimah`, `search_ark`, and the side doors (`explore_beit_midrash`, `explore_genizah`). Investigators suffer **1 Horror** (Will 3 negates) at the sight of nine motionless shrouded figures in the gloom.
- **`Event_Search_BeitMidrash`:** Lore check (Success 2). Finds the *Ma'aseh Buch* marginalia:
  - Sets `ark_clues += 1`.
  - Reveals the proper liturgical greeting (*"Shalom Aleichem, Malachei ha-Sharet"*) for Dialogue with the Minyan.
  - Reveals **Ark Clue #1**: *"The First and Third letters are identical to the Breath of Life (**Heh = 5**)."*
- **`Event_Search_Genizah`:** Requires picking the brass lock (`Observation` or `Agility` 2) or using a key from `search_vestibule_bench`.
  - Grants Unique Item **Silver Yad** (`has_silver_yad = true`).
  - Sets `ark_clues += 1`.
  - Reveals **Ark Clue #2**: *"Ten is the quorum of the Minyan (**Yod = 10**), and Six is the seal of the six days (**Vav = 6**)."*
- **`Event_Search_Crypt`:** Accessed via `explore_crypt` (unlocked after `search_bimah`).
  - Grants Unique Item **Tenth Tallit** (`has_tenth_tallit = true`).
  - Sets `ark_clues += 1`.
  - Reveals **Ark Clue #3**: *"The full Name reads **10 - 5 - 6 - 5** (Yod-Heh-Vav-Heh), summing to 26. Never touch the scroll with bare hands."*
  - Also reveals the **Coal Chute / Alley Grate** escape route back to `Cobblestone Alley`.

### D. Round-Timer Escalation (Mythos Phase Events)
Every Mythos Phase increments `round_count += 1` and checks thresholds:

1. **Round 2 (`Event_Round2_FirstLightDies`):**
   - `lights_extinguished = 1`.
   - Place a `Darkness` token in `Synagogue Vestibule`.
   - **Flip:** Remove `person_minyan_1` and `person_minyan_2` (unless calmed) and spawn **2 Ghosts** (*Minyan Shades*) in `Main Sanctuary`.
   - Flavor: *"The eastern chandelier gutters out. Two shrouded figures slowly turn their heads toward the doorway."*

2. **Round 4 (`Event_Round4_DoorsSlam`):**
   - `lights_extinguished = 2`, `exits_locked = true`.
   - Place a `Barricade` / `Lock` marker on the `Synagogue Vestibule` street door. Investigators can no longer exit via the front door unless they break the seal (`Strength` 4 or `ark_unlocked == true`) or use the `Crypt` alley grate.
   - **Flip:** Remove `person_minyan_3`, `person_minyan_4`, `person_minyan_5` and spawn **3 Zombies** (*Shrouded Corpses*).
   - Spawn **1 Witch** (*The Apostate Cantor*) in `Hidden Inner Sanctum` (or `Main Sanctuary` if Sanctum is unrevealed).
   - Flavor: *"The iron-bound street doors slam shut with the finality of a coffin lid. A rasping voice begins the midnight Kaddish."*

3. **Round 6 (`Event_Round6_MidnightChatzot`):**
   - `lights_extinguished = 3` (Sanctuary plunges into `Darkness` except where investigators carry light).
   - **Flip:** All remaining silent Person tokens (`person_minyan_6..9`) transform into **Ghosts** / **Zombies** (up to component limits).
   - **Apex Spawn:** If `angel_spawned == false`, set `angel_spawned = true` and spawn **1 Dimensional Shambler** (*Malakh ha-Mavet, the Angel of Death*) in `Main Sanctuary`.
   - Flavor: *"The twelfth stroke of midnight shatters the Ner Tamid. A towering silhouette of folded wings and starless eyes steps from behind the Ark."*

### E. Dialogue Trees

#### 1. Interacting with a Silent Shrouded Figure (`Event_Dialogue_Minyan`)
Clicking any `person_minyan_X` token opens a 3-branch Valkyrie dialogue:
- **Option A — *"Whisper the liturgical greeting: 'Shalom Aleichem...'"*** *(Enabled/highlighted if `Beit Midrash` clue found; otherwise requires Lore 3)*:
  - **Success:** The figure bows its head slightly and remains motionless. Set `minyan_calmed += 1` (prevents this token from flipping on its scheduled round) and reveals 1 random Ark hint if `ark_clues < 3`.
  - **Failure:** Your voice cracks. The figure hisses; remove the Person token and immediately spawn **1 Ghost** (`minyan_awakened += 1`).
- **Option B — *"Pull back the tallit hood to see their face."***
  - **Effect:** **2 Horror** (Will 3 negates 1). You see only hollow sockets and grave-dust. Immediately remove the Person token and spawn **1 Zombie** (`minyan_awakened += 1`).
- **Option C — *"Slip past quietly without speaking."***
  - **Effect:** Ends interaction safely with no state change.

#### 2. Interacting with the Empty Tenth Seat (`Event_Dialogue_TenthSeat`)
- **Trigger:** Available in `Main Sanctuary` once `round_count >= 3`.
- **Option A — *"Don the Tenth Tallit and step into the empty seat to recite Kaddish."* (Requires `has_tenth_tallit == true`):**
  - **Effect:** The investigator tests **Will 3**. On success, all Minyan monsters in `Main Sanctuary` are stunned/held for 1 full round while the chanting completes, giving allies time to open the Ark! On failure, the investigator suffers **2 Horror** and is **Restrained**.
- **Option B — *"Overturn the tenth chair."***
  - **Effect:** Immediately advances `round_count` escalation by spawning **1 Ghost**, but clears a path (removes `Barricade` if any) and grants 1 Clue.

### F. Custom Valkyrie Puzzle — The Torah Ark (*Aron Kodesh*)
- **Trigger:** Interacting with `search_ark` in `Main Sanctuary`.
- **Pre-Check:** If `has_silver_yad == false`, the investigator must pass **Will 3** or take **2 Damage (Wound)** from searing spiritual fire when touching the Ark's silver clasps.
- **Valkyrie Puzzle UI (`Code` Puzzle — 4-Digit Gematria Lock):**
  - The Ark doors are sealed by four rotating brass Hebrew-numeral dials representing the **Tetragrammaton (Yod - Heh - Vav - Heh)**.
  - **Solution Code:** **`10 - 5 - 6 - 5`** (or in Valkyrie 4-symbol Code UI: `1 - 5 - 6 - 5` / `Y - H - V - H` depending on digit/symbol mode; documented in-app as **10 / 5 / 6 / 5**).
  - *Bypass Option:* If investigators fail the puzzle 3 times or choose *"Smash the Ark locks"* (`Strength 4`), the Ark opens **but** immediately triggers `Event_Round6_MidnightChatzot` (spawning *Malakh ha-Mavet*!).
- **On Puzzle Solved (`ark_unlocked = true`):**
  - The Ark doors part. Inside rests the **Ketubah of the Divine Name** (`has_divine_name = true`).
  - If `exits_locked == true`, solving the Ark also weakens the apostate binding, reducing the Vestibule door lock check from `Strength 4` to `Strength 2` (or `Lore 2`).

### G. Win & Loss Conditions

#### Victory (`Event_Victory`)
- **Trigger Conditions:**
  1. `has_divine_name == true` (Investigators hold the **Ketubah of the Divine Name**).
  2. All surviving investigators are in `Cobblestone Alley` (`Street 1`)—either by unsealing the `Synagogue Vestibule` street door or escaping through the `Subterranean Burial Vault` (`Crypt`) alley grate.
- **Resolution Text:** *"You burst out into the freezing Riverfront air, clutching the parchment scroll to your chest. Behind you, the iron doors slam shut once more, and the nine voices inside fade into a single, long sigh. You have the Name—now you must face the man who summoned Ashmedai."*
- **Campaign Export:** Sets `campaign_divine_name = true` for **Scenario 4 (*The Lead Coffer*)**.

#### Defeat (`Event_Defeat`)
- **Trigger Conditions:**
  1. All investigators are eliminated (Wounded/Insane), **OR**
  2. *Malakh ha-Mavet* (Dimensional Shambler) completes its **Marked for the Tenth Seat** attack on the final standing investigator (`tenth_man_claimed = true`).
- **Resolution Text:** *"The twelfth chime dies away. A cold tallit settles over your shoulders, and your voice joins the nine others in endless, hollow prayer. The Minyan is complete—and no one will ever come to the patron's door."*
