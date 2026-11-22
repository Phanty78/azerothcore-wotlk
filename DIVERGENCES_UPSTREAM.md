# Écart avec AzerothCore upstream

État au 2026-11-22, branche `master` (`3a64e4b7a`) ; `feature/mod-world-party-scaling` reste
à `68beab6f3`.

- Upstream comparé : `0db8751d6` (`master`)
- Dernière fusion : `24acc74f8` (upstream `0db8751d6`, 135 commits), suivie de `3a64e4b7a`
- Aucun commit upstream en retard après la fusion ; images reconstruites depuis `master` (voir
  « État déployé »).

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
- **Upstream :** les 135 commits jusqu'à `0db8751d6` sont fusionnés dans `24acc74f8` ; les images
  ont été reconstruites depuis `master` (`3a64e4b7a`) et les conteneurs recréés.

## Dernière fusion upstream (135 commits)

- **Core :** dégâts de chute plafonnés par le temps de chute rapporté (#28383, moins de morts
  hardcore en chute), partage des dégâts sans les absorbs/résistances du receveur (#28445), cumul
  des `Spellsteal` répétés (#28521), état de remboursement abandonné au sertissage/enchantement et
  lignes orphelines supprimées, auras d'objets supprimés retirées à la connexion, réputation
  d'Alterac Valley corrigée, quêtes `QUEST_FLAGS_RAID` acceptées en raid (#28336), surcharge
  `Pet::GetNativeObjectScale` supprimée (taille visuelle des pets désormais native via
  `DisplayScale`, changement de comportement silencieux).
- **Scripts raids/donjons :** vague de 30 correctifs sniffés sur Trial of the Crusader (ToGC) ;
  neuf scripts d'instance alignés sur les standards de code, notamment Trial of the Champion,
  Halls of Reflection, Pit of Saron, Forge of Souls, Icecrown Citadel, Ruby Sanctum et Naxxramas.
- **Commandes / RBAC :** `.groupsummon` devient `.group summon` (#28534) ; `Instance.GMSummonPlayer`
  est supprimé au profit de la permission RBAC 54 « Summon non-GM players into instances », qui
  conditionne `.summon` de joueurs non-GM en instance et est accordée par défaut au rôle 192.
- **DB :** 39 mises à jour `db_world` (`2026_11_12_00` → `2026_11_22_02`) et 2 `db_auth`, dont
  `2026_11_22_00` (RBAC 54).
- **Impact sur le fork :** aucune personnalisation perdue. Régénération vanilla
  (`CONFIG_VANILLA_REGEN`), coûts de sorts vanilla (`SpellMgr` + table `vanilla_spell_cost`), taux
  créatures 1.35× via `conf/dist/env.ac` (`AC_RATE_CREATURE_*`), groupes de 6 via
  `mod-six-player-party`, hardcore remplacé par `mod-challenge-modes` et mises à jour SQL
  rangs/factions (`2026_10_*`) restent intacts. Huit fichiers sont touchés des deux côtés, sans
  conflit textuel ni sémantique ; seule même ligne écrite deux fois : créature 10817,
  `faction = 1055`, valeur identique.

### Impact sur les modules

Upstream n'a modifié aucun fichier sous `modules/` : `mod-world-party-scaling` (vendorisé) et les
dépôts imbriqués (`mod-challenge-modes`, `mod-hunger-thirst`, etc.) sont inchangés. Aucun module
du répertoire n'utilise `Instance.GMSummonPlayer` ni `.groupsummon` : la refonte des commandes et
la RBAC 54 ne demandent aucun correctif module.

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
4. Refaire un merge upstream régulièrement : la dernière fusion est `0db8751d6` (`24acc74f8`).

## État déployé

Les images `worldserver` et `authserver` ont été reconstruites depuis `master` (fusion
`24acc74f8` incluse, plus `3a64e4b7a`) et les conteneurs recréés via `docker compose`. Les mises à
jour SQL de la fusion sont appliquées au démarrage : 39 fichiers `db_world` et 2 `db_auth`, dont
`2026_11_22_00` pour la RBAC 54, désormais active. Le worldserver inclut
`modules/mod-six-player-party` (6 joueurs par groupe) et les patchs vanilla du fork ; un clone
propre du dépôt sans le module donnerait 5.
