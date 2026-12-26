![valary-mythic: six MythicMobs bosses with their skills](.github/banner.jpg)

# ValaryRPG bosses for MythicMobs

Six bosses with their skills, from the ValaryRPG server. The files are MythicMobs YAML: no jar, no spawners, no 3D models. More on the [portfolio](https://nyxon-dun.vercel.app/minecraft#bosses).

| Boss | Health | Damage | From |
|---|---:|---:|---|
| Terratron | 500 | 24 | expansion 1 |
| Geocron | 700 | 27 | expansion 1 |
| Sylvaron | 1300 | 29 | expansion 1 |
| Traghion | 2300 | 35 | expansion 1 |
| Larycan | 3000 | 44 | expansion 2 |
| Putran | 4200 | 46 | expansion 2 |

## Install

Copy `mobs/` to `plugins/MythicMobs/Mobs/` and `skills/` to `plugins/MythicMobs/Skills/`, then run `/mm reload`.

## Notes

- The models the files refer to (`bl_frankie`, `vine_guardian`, `am_goblin_boss`, `experience_golem`, `hv_selenia`) have their own license and are not in this repository. Without the model, the boss is an invisible skeleton or zombie with its boss bar and skills.
- `skills/Boss_Pin.yml` holds the boss at its spawn point during the intro.
- Secondary mobs (puddles, turrets, escorts, sources) are in the same file as their boss.
- Larycan's lines use arena offsets. They are part of the mechanic, not a list of spawners.
