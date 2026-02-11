# Volcano 8.51 avec Bots POLO

Ce projet est une version modifiée de Volcano (GameServer 8.51) avec le système de bots POLO intégré depuis Spectra 10.40.

## Fichiers ajoutés

### Fichiers de bots:
- **BotNames.h** - Liste de noms pour les bots
- **PlayerBots.h** - Logique principale des bots POLO (2230 lignes)
- **Bots.h** - Fonctions de spawn des bots
- **ServerBotManager.h** - Gestionnaire de spawn des bots côté serveur
- **AIController.h** - Contrôle et comportement de l'IA

### Modifications des fichiers existants:

#### framework.h
- Ajout des variables globales pour les bots (Globals::bBotsEnabled, MaxBotsToSpawn, etc.)
- Ajout des variables pour les cosmétiques (Characters, Pickaxes, Backpacks, Gliders, Contrails, Dances)
- Ajout des variables pour les structures de construction (Floor, Roof, Stair, Wall, EditTool)
- Ajout des arrays PlayerStarts et BuildingFoundations
- Ajout des fonctions helper (SpawnActor, StaticLoadObject, VirtualHook, GetDefObj)
- Ajout des pointeurs de fonction pour les abilities (GiveAbilityOG, AbilitySpecConstructor, etc.)

#### gaymode.h
- Ajout de l'initialisation des cosmétiques des bots au démarrage
- Ajout de l'initialisation du ServerBotManager
- Ajout de la création de l'AIDirector et AIGoalManager
- Ajout du chargement des PlayerStarts et BuildingFoundations
- Ajout du spawn automatique des bots quand le match est prêt
- Support pour jusqu'à 80 bots configurables via Globals::MaxBotsToSpawn

#### dllmain.cpp
- Ajout des includes pour les bots
- Les bots sont initialisés automatiquement via gaymode.h

## Configuration

Dans `framework.h` (namespace Globals):
```cpp
bool bBotsEnabled = true;          // Activer/désactiver les bots
int MaxBotsToSpawn = 80;          // Nombre de bots à spawn (max 100)
int MinPlayersForEarlyStart = 80; // Minimum de joueurs pour démarrer
int MaxPlayersPerTeam = 1;        // Joueurs par équipe
```

## Fonctionnalités des Bots POLO

Les bots incluent:
- ✅ Spawn automatique au démarrage de la partie
- ✅ Cosmétiques aléatoires (skins, pickaxes, backpacks, gliders, contrails, emotes)
- ✅ Noms personnalisés
- ✅ Système de looting
- ✅ Construction (murs, sols, escaliers, toits)
- ✅ Combat et ciblage des joueurs
- ✅ Navigation et pathfinding
- ✅ États de jeu (Warmup, Bus, Skydiving, Gliding, Landed, Looting, Combat, Healing)
- ✅ Comportements variés (emotes, approche des joueurs, combat, etc.)

## Compilation

1. Ouvrir `Volcano-8.51.sln` dans Visual Studio 2022
2. Sélectionner la configuration **Release x64**
3. Build → Build Solution (ou F7)
4. La DLL sera générée dans `x64/Release/Volcano-8.51.dll`

## Notes importantes

### Offsets à adapter
Certains offsets de Spectra 10.40 doivent être adaptés pour la version 8.51. Les hooks suivants sont commentés et nécessitent de trouver les bons offsets:

Dans **ServerBotManager.h**:
- `SpawnBot` hook (était 0x12B1C50 en 10.40)

Dans **AIController.h**:
- `OnActorBump` VTable hook (était index 0x8D en 10.40)

Ces offsets devront être trouvés via reverse engineering de FortniteGame-Win64-Shipping.exe version 8.51.

### Fonctions helper à adapter
Les fonctions suivantes ont des offsets à vérifier:
- `GiveAbilityOG`
- `AbilitySpecConstructor`
- `InternalTryActivateAbility`
- `GiveAbilityAndActivateOnce`

## Structure du code

```
Volcano-8.51-Bots/
├── BotNames.h           # Noms des bots
├── PlayerBots.h         # Classe PlayerBot principale
├── Bots.h              # SpawnPlayerBot()
├── ServerBotManager.h  # Hook SpawnBot
├── AIController.h      # Comportement IA
├── framework.h         # Variables globales + helpers
├── gaymode.h           # Initialisation (modifié)
├── dllmain.cpp         # Entry point (modifié)
└── sdk/                # SDK Fortnite 8.51
```

## Dépannage

### Erreur C2065 (identificateur non déclaré)
- Vérifier que tous les includes sont corrects
- Vérifier l'ordre des includes (framework.h doit être inclus en premier)
- S'assurer que le SDK est complet

### Les bots ne spawent pas
- Vérifier que `Globals::bBotsEnabled = true`
- Vérifier les logs pour voir si le ServerBotManager est créé
- Vérifier que les PlayerStarts sont trouvés

### Crash au spawn des bots
- Les offsets pour SpawnBot doivent être corrects
- Le ServerBotManager doit être correctement initialisé
- Vérifier que les cosmétiques sont chargés

## Crédits

- **Spectra 10.40** par PongooDev - Système de bots POLO original
- **Volcano 8.51** par Heliato - GameServer 8.51 de base
- Adaptation et intégration - Ce projet

## Licence

Ce projet est à des fins éducatives uniquement. Respectez les conditions d'utilisation d'Epic Games.
