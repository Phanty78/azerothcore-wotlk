# Écart avec AzerothCore upstream

État au 2026-11-11, branches `master` et `feature/mod-world-party-scaling` (même commit).

- Upstream comparé : `0ebbf6f89` (`master`)
- Dernière fusion : `7411801c2` (upstream `0ebbf6f89`, 63 commits)
- Aucun commit upstream en retard au moment de la fusion ; aucun rebuild lancé.

## Réponse courte

- **Groupes de 6 : oui, c'est isolé.** Le core ne contient plus la politique « 6 » : `MAXGROUPSIZE`
  est revenu à 5 et un hook générique `GroupScript::GetMaxPartySize()` permet au module
  `mod-six-player-party` de fournir la valeur 6. Sans le module, la limite de groupe revient à 5.
- **Le reste du core : non, pas encore.** Le core porte encore des patchs de gameplay vanilla
  (régénération, coûts de mana, taux des créatures, factions hostiles, pets/stats). Ce ne sont pas
  des modules.
- **Modules :** un seul est suivi dans le dépôt serveur, `mod-world-party-scaling` (copie
  vendorisée). Les dix autres, dont `mod-six-player-party`, sont des dépôts git séparés, ignorés
  par le dépôt serveur.
- **Upstream :** les 63 commits jusqu'à `0ebbf6f89` sont fusionnés dans `7411801c2` ; aucun
  rebuild n'a été lancé.

## Dernière fusion upstream (63 commits)

- **Core :** `ModuleDatabasePool` passe en asynchrone (API changée, voir plus bas), nouvel
  `ItemRecovery` (objets rendus tels quels, suivi vendu/désenchanté, option
  `ItemDelete.Disenchant`), resynchronisation de l'état de vol après `Fear`/`Confuse`, hook
  `OnPlayerCanSpeakUnlearnedLanguage`, taunt immunisé qui génère de l'aggro, `Deterrence` conservée
  sous `Dismantle` en double wielding, pas d'assistance tierce sur les duellistes, `Retribution Aura`
  qui ne rate plus, `Seal of Righteousness` arrondi, `Rising Anger` cumulé entre vassaux Snobold,
  `Life Tap` corrigé, `Sword Spec`/`Sudden Death`, `Glyph of Disease`, `Molten Armor` vs `Combustion`,
  `Oil of Immolation`, pets DK affectés par le hâte, `Prowl` débloqué, sorts de gameobject sans
  propriétaire énergisés sur leur cible, base de données de modules asynchrone.
- **Scripts raids/donjons :** Ulduar (Razorscale réécrit, Freya/Ward of Life, Thorim, Flame
  Leviathan, Yogg-Saron, Runic Colossus, XT-002), Sunwell (IDs DBC, état de la barrière de feu),
  Trial of the Crusader (Val'kyr lootables, déblocage ToGC), Karazhan (minuteur de triche de
  Medivh, échecs), Obsidian Sanctum (portail du Crépuscule), Terokkar (embuscade Thandol Span),
  DK/Warlock/Warrior/Paladin (sorts).
- **DB :** 22 mises à jour importées (1 `db_characters`, 21 `db_world`) — loot, SAI, conditions,
  sorts, quêtes, modèles de créatures, objets.
- **CI :** publication d'une image Docker ACDB, suite e2e de récupération d'objets.

### Impact sur les modules

`ModuleDatabasePool` expose désormais `SetConnectionInfo(info, asyncThreads, synchThreads)` et
répartit les requêtes entre connexions async et synch : chaque prepared statement doit être marqué
`CONNECTION_ASYNC`, `CONNECTION_SYNCH` ou `CONNECTION_BOTH` selon les appels qui l'utilisent. Un
statement absent de la connexion sur laquelle il tourne déclenche un assert. Aucun module du
répertoire `modules/` n'implémente ce pool aujourd'hui, donc pas de correctif module nécessaire.

## Ce qui reste dans le core

| Sujet | Fichiers principaux | Pourquoi |
|---|---|---|
| Groupes de 6 | `Groups/*`, `Maps/Map.cpp`, `LFG/*`, `Achievements/*`, `Handlers/ChatHandler.cpp`, `Entities/Unit/Unit.cpp`, `Scripting/*` | Hook runtime et sémantique « une party = un groupe logique » ; `MAXGROUPSIZE=5`. La valeur 6 est dans le module. |
| Régénération vanilla | `Entities/Player/Player.cpp`, `Entities/Unit/StatSystem.cpp`, `World/WorldConfig.*`, `worldserver.conf.dist` | Formules 1.12.1, `VanillaRegen.Enable`, suppression du boost 3.3 bas niveau. |
| Coûts de mana vanilla | `Spells/SpellInfo.cpp`, `Spells/SpellMgr.*` | Table `vanilla_spell_cost` et calcul des coûts. |
| Taux créatures / pets | `Entities/Creature/Creature.*`, `Entities/Pet/Pet.cpp`, `Entities/Unit/Unit.cpp`, `Globals/ObjectMgr.cpp` | Taux vanilla, exclusion pets/totems, `Pet.RankMod.Health` retiré. |
| Factions / élites | SQL world + `ObjectMgr.cpp` | Restauration des rouges/élites vanilla. |

## Ce qui n'est pas dans le core

| Élément | Statut |
|---|---|
| `mod-world-party-scaling` | **Suivi** dans le dépôt serveur (vendorisé), alors qu'un dépôt public existe. |
| `mod-six-player-party` | Dépôt séparé, public : https://github.com/Phanty78/mod-six-player-party |
| `mod-ah-bot-plus`, `mod-challenge-modes`, `mod-combat-ai`, `mod-forever-journal`, `mod-hunger-thirst`, `mod-hunts`, `mod-living-world`, `mod-vanilla-spell-cost`, `mod-weather-vibe` | Clones git séparés, ignorés par le dépôt serveur. |
| Config | `conf/dist/env.ac` (taux, XP −10 %, aggro, regen). |
| SQL | 5 mises à jour `db_world` (regen, élites, factions, coûts de mana). |
| Docker / docs | `apps/docker/entrypoint.sh`, guides, changelog. |

## Pour se rapprocher de « core + modules »

1. Décider du sort des patchs vanilla : les garder comme patch core documenté, ou les extraire en
   modules quand c'est possible.
2. Sortir `mod-world-party-scaling` du dépôt serveur et le cloner comme les autres, si son dépôt
   public est à jour.
3. Garder `mod-six-player-party` en dépôt séparé, avec le hook core documenté dans `docs/CORE.md`.
4. Refaire un merge upstream régulièrement : la dernière fusion est `0ebbf6f89` (`7411801c2`).

## État déployé

Le conteneur `ac-worldserver` n'a pas été rebuild : il tourne encore sur l'ancien binaire hardcodé
6. Un rebuild depuis ce checkout inclut `modules/mod-six-player-party` et donne 6 ; un clone propre
du dépôt serveur sans le module donne 5.

La fusion upstream est purement Git : aucun rebuild n'a été lancé. La prochaine compilation devra
aussi appliquer les mises à jour DB apportées par upstream : la migration `acore_string`
(breaking change), puis les 22 nouveaux fichiers SQL de cette fusion (1 `db_characters`, 21
`db_world`). L'option `ItemDelete.Disenchant` (défaut `0`) n'a pas besoin d'être activée.
