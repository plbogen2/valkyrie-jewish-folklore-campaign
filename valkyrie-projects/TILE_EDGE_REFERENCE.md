# Tile Edge Reference (Doors, Walls, Open Connections)

Per-slot edge inventory for every `TileSide*` used in the 4-part campaign (`01-sifted-ashes`, `02-bread-and-salt`, `03-the-tenth-man`, `04-the-lead-coffer`).

**Slot convention (`rotation=0`):**
- `2x1` tiles (`7.0 × 3.5`): 6 edge slots — `N1` `(1.75, 0)`, `N2` `(5.25, 0)`, `E1` `(7.0, -1.75)`, `S1` `(1.75, -3.5)`, `S2` `(5.25, -3.5)`, `W1` `(0, -1.75)`.
- `2x2` tiles (`7.0 × 7.0`): 8 edge slots — `N1` `(1.75, 0)`, `N2` `(5.25, 0)`, `E1` `(7.0, -1.75)`, `E2` `(7.0, -5.25)`, `S1` `(1.75, -7.0)`, `S2` `(5.25, -7.0)`, `W1` `(0, -1.75)`, `W2` `(0, -5.25)`.

---

## TileSide Edge Counts & Labels (`rotation=0`)

| TileSide | Size | Doors | Walls | Open | Door Slots | Wall Slots | Open Slots |
|---|---|---:|---:|---:|---|---|---|
| `TileSideAlley` | 2x1 | 3 | 1 | 2 | `N1`, `E1`, `W1` | `S2` | `N2`, `S1` |
| `TileSideAltarChamber` | 2x1 | 3 | 3 | 0 | `N1`, `S2`, `W1` | `N2`, `E1`, `S1` | — |
| `TileSideAntechamber` | 2x1 | 4 | 2 | 0 | `N2`, `E1`, `S1`, `W1` | `N1`, `S2` | — |
| `TileSideBalcony` | 2x1 | 2 | 4 | 0 | `E1`, `S2` | `N1`, `N2`, `S1`, `W1` | — |
| `TileSideBandstand` | 2x2 | 0 | 0 | 8 | — | — | `N1`, `N2`, `E1`, `E2`, `S1`, `S2`, `W1`, `W2` |
| `TileSideBasement` | 2x2 | 3 | 5 | 0 | `E1`, `S1`, `W1` | `N1`, `N2`, `E2`, `S2`, `W2` | — |
| `TileSideBathroom` | 2x1 | 2 | 4 | 0 | `N1`, `W1` | `N2`, `E1`, `S1`, `S2` | — |
| `TileSideBedroomMAD25` | 2x1 | 1 | 5 | 0 | `N1` | `N2`, `E1`, `S1`, `S2`, `W1` | — |
| `TileSideBurialChamber` | 2x1 | 3 | 3 | 0 | `N2`, `S2`, `W1` | `N1`, `E1`, `S1` | — |
| `TileSideChapelMAD25` | 2x1 | 3 | 3 | 0 | `E1`, `S1`, `S2` | `N1`, `N2`, `W1` | — |
| `TileSideClearing1` | 2x1 | 0 | 0 | 6 | — | — | `N1`, `N2`, `E1`, `S1`, `S2`, `W1` |
| `TileSideConservatory` | 2x2 | 2 | 2 | 4 | `E2`, `S1` | `E1`, `S2` | `N1`, `N2`, `W1`, `W2` |
| `TileSideDiningRoom` | 2x2 | 5 | 3 | 0 | `N1`, `E2`, `S1`, `W1`, `W2` | `N2`, `E1`, `S2` | — |
| `TileSideEntryHall` | 2x1 | 5 | 1 | 0 | `N1`, `N2`, `E1`, `S1`, `S2`, `W1` (6) | — | — |
| `TileSideHall1` | 2x1 | 4 | 2 | 0 | `N1`, `E1`, `S2`, `W1` | `N2`, `S1` | — |
| `TileSideHall2` | 2x1 | 5 | 1 | 0 | `N1`, `N2`, `E1`, `S1`, `W1` | `S2` | — |
| `TileSideHallChamber1` | 2x1 | 4 | 2 | 0 | `N1`, `E1`, `S1`, `W1` | `N2`, `S2` | — |
| `TileSideHollowGrove` | 2x1 | 0 | 0 | 6 | — | — | `N1`, `N2`, `E1`, `S1`, `S2`, `W1` |
| `TileSideInnerSanctum` | 2x1 | 3 | 3 | 0 | `E1`, `S1`, `W1` | `N1`, `N2`, `S2` | — |
| `TileSideKitchen` | 2x1 | 1 | 5 | 0 | `N2` | `N1`, `E1`, `S1`, `S2`, `W1` | — |
| `TileSideLibrary` | 2x1 | 3 | 3 | 0 | `N1`, `E1`, `W1` | `N2`, `S1`, `S2` | — |
| `TileSideLibraryArchives` | 2x1 | 4 | 2 | 0 | `N1`, `E1`, `S1`, `W1` | `N2`, `S2` | — |
| `TileSideLobbyMAD25` | 2x2 | 6 | 2 | 0 | `E1`, `E2`, `S1`, `S2`, `W1`, `W2` | `N1`, `N2` | — |
| `TileSideLounge` | 2x2 | 4 | 4 | 0 | `N2`, `E2`, `S2`, `W1` | `N1`, `E1`, `S1`, `W2` | — |
| `TileSideLoungeMAD25` | 2x1 | 4 | 2 | 0 | `N2`, `E1`, `S2`, `W1` | `N1`, `S1` | — |
| `TileSideLoungeMAD26` | 2x1 | 2 | 4 | 0 | `N1`, `E1` | `N2`, `S1`, `S2`, `W1` | — |
| `TileSideOfficeMAD25` | 2x1 | 2 | 4 | 0 | `S1`, `W1` | `N1`, `N2`, `E1`, `S2` | — |
| `TileSideParkPond` | 2x2 | 0 | 0 | 8 | — | — | `N1`, `N2`, `E1`, `E2`, `S1`, `S2`, `W1`, `W2` |
| `TileSidePharmacy` | 2x1 | 3 | 3 | 0 | `N2`, `E1`, `W1` | `N1`, `S1`, `S2` | — |
| `TileSideResearchLibrary` | 2x1 | 4 | 2 | 0 | `N2`, `E1`, `S1`, `S2` | `N1`, `W1` | — |
| `TileSideRootCellar` | 2x2 | 1 | 3 | 4 | `N1` (yard-side open) | `E2`, `S1`, `S2`, `W2` (cellar) | `N1`, `N2`, `E1`, `W1` (yard) |
| `TileSideRuinedChamber` | 2x1 | 1 | 5 | 0 | `W1` | `N1`, `N2`, `E1`, `S1`, `S2` | — |
| `TileSideStorageChamber` | 2x1 | 3 | 3 | 0 | `E1`, `S2`, `W1` | `N1`, `N2`, `S1` | — |
| `TileSideStreet2` | 2x1 | 1 | 1 | 4 | `N2` | `N1` | `E1`, `S1`, `S2`, `W1` |
| `TileSideStreetCorner1` | 2x1 | 1 | 0 | 5 | `N2` | — | `N1`, `E1`, `S1`, `S2`, `W1` |
| `TileSideStudy` | 2x1 | 4 | 2 | 0 | `N2`, `E1`, `S2`, `W1` | `N1`, `S1` | — |
| `TileSideToolShed` | 2x2 | 0 | 0 | 8 | — | — | `N1`, `N2`, `E1`, `E2`, `S1`, `S2`, `W1`, `W2` |
| `TileSideVault` | 2x1 | 0 | 6 | 0 | — | `N1`, `N2`, `E1`, `S1`, `S2`, `W1` | — |
| `TileSideViewingRoom1` | 2x1 | 2 | 4 | 0 | `S2`, `W1` | `N1`, `N2`, `E1`, `S1` | — |
| `TileSideYard1MAD25` | 2x2 | 0 | 0 | 8 | — | — | `N1`, `N2`, `E1`, `E2`, `S1`, `S2`, `W1`, `W2` |
| `TileSideYard2` | 2x1 | 0 | 0 | 6 | — | — | `N1`, `N2`, `E1`, `S1`, `S2`, `W1` |
