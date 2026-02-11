# Correctifs pour résoudre les erreurs de compilation

## Erreur C2065: identificateur non déclaré

### 1. Problème: `Log` non déclaré dans PlayerBots.h

**Solution**: Remplacer `Log()` par `LOG_()` partout dans PlayerBots.h

Rechercher et remplacer:
```
Log(" -> LOG_("
```

### 2. Problème: `SpawnActor` non défini

**Solution**: Le template `SpawnActor` est maintenant dans framework.h. Assurez-vous que framework.h est inclus.

### 3. Problème: `StaticLoadObject` non défini

**Solution**: Le template `StaticLoadObject` est maintenant dans framework.h. Il utilise l'offset 0x1F38190 pour la version 8.51.

### 4. Problème: Types manquants du SDK

Si vous obtenez des erreurs sur des types comme:
- `UFortAthenaAIBotCustomizationData`
- `UFortServerBotManagerAthena`
- `AFortAthenaAIBotController`
- `UFortAthenaAIBotPathFollowingComponent`

**Solution**: Ces types doivent être présents dans le SDK. Vérifiez que le SDK est complet et que tous les fichiers dans `sdk/SDK/` sont bien inclus.

### 5. Problème: `UKismetMathLibrary` ou `UKismetStringLibrary` non trouvés

**Solution**: Ces classes font partie du SDK. Assurez-vous que:
```cpp
#include "sdk/SDK.hpp"
using namespace SDK;
```
est présent dans framework.h

### 6. Problème: `ABuildingContainer` non défini

**Solution**: Cette classe doit être dans le SDK. Si elle n'y est pas, commentez les lignes qui l'utilisent dans PlayerBots.h:
```cpp
// ABuildingContainer* NearestChest = nullptr;
```

## Offsets manquants pour 8.51

Les offsets suivants doivent être trouvés via IDA/Ghidra sur FortniteGame-Win64-Shipping.exe 8.51:

### Dans ServerBotManager.h:
```cpp
// Ligne 118 - UFortServerBotManagerAthena::SpawnBot
// Spectra 10.40 offset: 0x12B1C50
// TODO: Trouver offset 8.51
MH_CreateHook((LPVOID)GetOffsetBRUH(0x????), SpawnBot, (LPVOID*)&SpawnBotOG);
```

### Dans AIController.h:
```cpp
// VTable index pour UPathFollowingComponent::OnActorBump
// Spectra 10.40 index: 0x8D
// TODO: Vérifier si l'index est le même pour 8.51
VirtualHook<UPathFollowingComponent>(0x8D, OnActorBump, (LPVOID*)&OnActorBumpOG);
```

### Dans framework.h:
```cpp
// Ces fonctions sont utilisées par les bots mais les offsets ne sont pas définis
// Ils devront être trouvés si nécessaire:

static void(*GiveAbilityOG)(UAbilitySystemComponent*, FGameplayAbilitySpecHandle*, FGameplayAbilitySpec) = nullptr;
static void (*AbilitySpecConstructor)(FGameplayAbilitySpec*, UGameplayAbility*, int, int, UObject*) = nullptr;
static bool (*InternalTryActivateAbility)(...) = nullptr;
static FGameplayAbilitySpecHandle(*GiveAbilityAndActivateOnce)(...) = nullptr;
```

## Problèmes d'includes circulaires

Si vous obtenez des erreurs d'includes circulaires:

1. **Ordre des includes dans dllmain.cpp**:
```cpp
#include "gaymode.h"
#include "framework.h"
#include "PC.h"
#include "Farming.h"
#include "Teams.h"
#include "Pawn.h"
#include "Vehicles.h"
#include "backend.h"

// Bot includes (à la fin)
#include "BotNames.h"
#include "PlayerBots.h"
#include "Bots.h"
#include "ServerBotManager.h"
#include "AIController.h"
```

2. **Ordre des includes dans gaymode.h**:
```cpp
#include "Teams.h"
#include "Looting.h"
#include "BotNames.h"
#include "Bots.h"
```

3. **ServerBotManager.h et PlayerBots.h**:
   - ServerBotManager.h doit inclure PlayerBots.h
   - PlayerBots.h ne doit PAS inclure ServerBotManager.h
   - Bots.h peut inclure les deux

## Warnings courants

### Warning C4244: conversion possible perte de données
C'est normal avec les conversions de types Unreal Engine. Peut être ignoré en mode Release.

### Warning C4267: conversion de 'size_t' en 'int'
Peut être corrigé en utilisant `static_cast<int>()`:
```cpp
int size = static_cast<int>(Characters.size());
```

## Test de compilation étape par étape

1. **Premier test**: Commentez tout le contenu de PlayerBots.h après les enums et la structure de base
2. **Deuxième test**: Décommentez progressivement les méthodes
3. **Troisième test**: Activez les hooks dans ServerBotManager.h et AIController.h

## Si tout échoue

Option nucléaire - Désactiver temporairement les bots:

Dans `framework.h`:
```cpp
namespace Globals {
    bool bBotsEnabled = false;  // Désactiver les bots
    // ...
}
```

Dans `gaymode.h`, commentez tout le code lié aux bots:
```cpp
// if (Globals::bBotsEnabled) { ... }
```

Cela permettra au projet de compiler sans les bots, puis vous pourrez les réactiver progressivement.
