# Death Guard for Dawn of War IV

A faction pack for [DoW4 Factions](https://github.com/narfman0/dow4-factions): **Death Guard** as its own entry in the
skirmish lobby, playing on the Space Marines rules. Single-player skirmish only.

**Status:** experimental. It loads, shows its own models, and its AI won its check match; nobody has played it by hand yet.

<!-- base -->
<!-- /base -->

## Commanders

| Commander | Rules of | |
|---|---|---|
| Mortarion | `unit_spm_primarch_lion` | The Death Lord, Daemon Primarch of Nurgle (Primarch rules). |
| Lord of Contagion | `unit_spm_termcptuniq_default` | Reaps with the great scythe (Terminator Captain rules). |
| Malignant Plaguecaster | `unit_spm_chflibruniq_default` | Breathes plague (Chief Librarian rules). |
| Herald of Nurgle | `unit_spm_chaplainuniq_default` | Counts the poxes aloud (Chaplain rules). |
| Plague Champion | `unit_spm_phoboscptuniq_default` | Walks where nothing lives (Phobos Captain rules). |

## Units

| Death Guard | Space Marines unit it is a twin of |
|---|---|
| Poxwalkers | `unit_spm_infiltrat*` |
| Plague Marines | `unit_spm_intercessor*` |
| Plague Spewers | `unit_spm_infernus*` |
| Plague Cleavers | `unit_spm_asintercessor*` |
| Rot Raptors | `unit_spm_asintjumppack*` |
| Plaguebearers | `unit_spm_bladeguard*` |
| Blight Launchers | `unit_spm_eliminator*` |
| Melta Plague Marines | `unit_spm_eradic*` |
| Blightlord Terminators | `unit_spm_terminator*` |
| Blight Drones | `unit_spm_outrider*` |
| Plague Dreadnought | `unit_spm_dreadnoughtrdm*` |
| Plague Hulk | `unit_spm_invictor*` |
| Chaos Predator | `unit_spm_gladiator_reaper*` |
| Chaos Vindicator | `unit_spm_gladiator_valiant*` |
| Chaos Land Raider | `unit_spm_repulsorexec*` |
| Mortarion | `unit_spm_primarch*` |
| Lord of Contagion | `unit_spm_termcptuniq*` |
| Malignant Plaguecaster | `unit_spm_chflibruniq*` |
| Herald of Nurgle | `unit_spm_chaplainuniq*` |
| Plague Champion | `unit_spm_phoboscptuniq*` |

## Buildings

| Death Guard | Space Marines building it is a twin of |
|---|---|
| Desecrated Stronghold | `bdg_spm_hq*` |
| Chaos Temple | `bdg_spm_production1*` |
| Machine Pit | `bdg_spm_production2*` |
| Daemon Pit | `bdg_spm_production3*` |
| Sacrificial Circle | `bdg_spm_researchcenter*` |
| Warp Gate | `bdg_spm_redeployment*` |
| Dreadclaw | `bdg_spm_droppod*` |
| Listening Post | `bdg_spm_listeningpost*` |
| Plasma Generator | `bdg_spm_powergenerator*` |
| Power Node | `bdg_spm_powernode*` |
| Heavy Bolter Turret | `bdg_spm_turretsmall*` |
| Hellfire Tower | `bdg_spm_turretlarge*` |

## Install

1. Install the DoW4 Factions plugin (see its README).
2. Copy this repository's `pack/` folder to `BepInEx/plugins/DoW4Factions/packs/dgu/`.
3. Pick **Death Guard** in the skirmish lobby's faction list.

## What is in this repository

Data tables only: identifiers, donor links, names and numbers (`pack/*.json`), MIT licence. No models,
pictures or audio are included or distributed. `mapping.json` and `voices.json` describe which model and
voice set go with which unit; the files themselves are built locally with the DoW4 Factions tools from art
you already have and stay on your machine.

Unofficial fan project. Warhammer 40,000 and Dawn of War are trademarks of Games Workshop; Dawn of War IV
is by KING Art Games.

## Screenshots

<!-- shots -->
<!-- /shots -->

## State on 2026-12-28

- **Models:** 37 of 37 photographed in the last tour.
- **Skirmish AI:** check match **won** (this faction on VeryHard with two stock allies against three VeryEasy opponents, one map).
- **Resource:** **Contagion**: Spreads with every point held and with time.
- **Mortarion** is a stand-in in this pack: the model is Ultimate Apocalypse's Daemon Prince of Nurgle. A model of your own goes over it as `models/override/mortarion.tyrm` (`tools/pack_override.py`).
- **Buildings** are the Chaos Space Marines' in this legion's colours.

Not tested: playing it by hand, the HUD colour, voices by ear, animations judged in motion, stratagem and ability names on screen, other maps, matches between two Chaos factions.
