# Écart avec AzerothCore upstream

État au 2026-11-27, branche `master` (`d077d6fca`) ; `feature/mod-world-party-scaling` reste
à `68beab6f3`.

- Upstream comparé : `8e27b161d` (`master`)
- Dernière fusion : `d077d6fca` (upstream `8e27b161d`, 52 commits)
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
  vendorisée). Les quatorze autres, dont `mod-six-player-party` et les deux ajoutés le
  2026-12-02 (`mod-ground-telegraphs`, `mod-retail-professions`), sont des dépôts git séparés,
  ignorés par le dépôt serveur.
- **Upstream :** les 52 commits jusqu'à `8e27b161d` sont fusionnés dans `d077d6fca` ; les images
  ont été reconstruites depuis `master` et les conteneurs recréés.

## Dernière fusion upstream (52 commits)

- **Core :** port de **SpellHistory** (#28578) — les cooldowns migrent de `Player`/`Pet`/`Creature`
  vers `Spells/SpellHistory` ; schéma `character_spell_cooldown`/`pet_spell_cooldown` migré
  (`categoryId`, `categoryEnd`, `needSend` supprimé) et nouvelle table `character_pet_autocast` ;
  snapshot du pourcentage de soin sur les HoT (#28558) ; `ALLOW_CAST_WHILE_CASTING` déclenché
  (#28541) ; créatures tuées en vol qui tombent (#28485) mais pas les enracinées (#28583) ;
  éjection des passagers morts de véhicule (#28206), sorties sous le sol évitées (#28542) ;
  autocast des familiers temporaires sauvegardé (#28561) et activé par défaut (#28480).
- **Scripts raids :** Sapphiron (#28559, #28568 : timing, l'Ice Block ne protège plus les mêlées),
  Cristal d'Obedience (#28569), Overload de Flame Leviathan implémenté (#28528), ToC pics et
  Twin Val'kyr (#28582, #28539), phase 3 de Malchezaar (#28549), Al'ar (#28570), Malacrass
  (#28556), Archimonde (#28547), lockdown Wintergrasp/VoA (#28575, #28537).
- **DB :** 16 mises à jour `db_world`, 2 `db_characters` (dont la migration SpellHistory
  `2026_11_27_00`) ; Poison Water réservée aux Taurens (#28566), anneau de Nozdormu sans
  duplication (#28574), maîtrises d'alchimie (#28550), Darkmoon (#28560), Hyènes de Gordok
  (#28555).
- **Impact sur le fork :** aucune personnalisation perdue ; aucun conflit au merge (six fichiers
  touchés des deux côtés, hunks distincts). Une adaptation module : `mod-combat-ai` utilisait
  `Creature::GetSpellCooldown`, supprimée par le port SpellHistory — remplacée par
  `GetSpellHistory()->IsReady(spellInfo)` (`mod-combat-ai@339b0ae`).

### Impact sur les modules

Upstream n'a modifié aucun fichier sous `modules/`. La seule adaptation est le correctif
`mod-combat-ai` ci-dessus ; aucun autre module n'utilise les APIs cooldown supprimées
(`GetSpellCooldown`/`AddSpellCooldown`/etc., vérifié par grep sur tous les modules).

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
4. Refaire un merge upstream régulièrement : la dernière fusion est `8e27b161d` (`d077d6fca`).

## État déployé

Les images `db-import`, `worldserver` et `authserver` ont été reconstruites depuis `master`
(fusion `d077d6fca`) et les conteneurs recréés via `docker compose`. Les mises à jour SQL sont
appliquées par le service `db-import` (l'updater intégré du worldserver est désactivé dans
l'image : `AC_UPDATES_ENABLE_DATABASES=0`) : 18 fichiers ce 27 novembre, dont la migration
SpellHistory de schéma. Contrôles post-déploiement : monde démarré sans erreur (le seul « Can't
set process priority class » est l'avertissement Docker habituel), ports 8085 et 3724 en écoute,
`character_settings` (38), `vanilla_spell_cost` (370), rangs/factions restaurés intacts. Le
worldserver inclut toujours `mod-six-player-party` (6 joueurs par groupe) et les patchs vanilla ;
un clone propre du dépôt sans le module donnerait 5. Rollback :
`backups/predeploy-20261127-175101` (dumps MySQL + `rollback-images.txt`).
