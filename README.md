# Boss MythicMobs di ValaryRPG

Sei boss usati in produzione, con le skill. I file sono YAML di MythicMobs: niente jar, niente spawner, niente modello 3D.

I modelli citati (`bl_frankie`, `vine_guardian`, `am_goblin_boss`, `experience_golem`, `hv_selenia`) non sono in questo repository. Sono asset con licenza propria. Senza il modello il boss resta uno scheletro o uno zombie invisibile, con la bossbar e le skill.

| Boss | Vita | Danno | Cartella di origine |
|---|---:|---:|---|
| Geocron | 700 | 27 | espansione 1 |
| Sylvaron | 1300 | 29 | espansione 1 |
| Terratron | 500 | 24 | espansione 1 |
| Traghion | 2300 | 35 | espansione 1 |
| Larycan | 3000 | 44 | espansione 2 |
| Putran | 4200 | 46 | espansione 2 |

`skills/Boss_Pin.yml` inchioda il boss al punto di spawn durante l'intro. I mob secondari (pozzanghere, torrette, scorte, fonti) stanno nello stesso file del boss. Le linee di Larycan usano offset dell'arena: sono la meccanica, non una lista di spawner.

Copia `mobs/` in `plugins/MythicMobs/Mobs/` e `skills/` in `plugins/MythicMobs/Skills/`, poi `/mm reload`.

Il video di un fight non è in questo repository. Sul portfolio c'è lo spazio pronto.
