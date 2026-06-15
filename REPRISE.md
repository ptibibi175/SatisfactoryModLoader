# Reprise portage Satisfactory 1.2

Date: 2026-06-15

## Etat general

- Branche: `port-1.2`
- Objectif: porter et compiler le workspace Satisfactory/SML/mods pour Satisfactory 1.2.
- UE-CSS 5.6.1 est installe et enregistre.
- Les anciennes erreurs dues au moteur 5.3.2 ne sont plus le bloqueur principal.
- La compilation s'arrete maintenant pendant UnrealHeaderTool sur les specifiers Factory dedicated server/client.

## Moteur Unreal

Moteur installe:

```text
H:\Modding\Tools\Unreal Engine - CSS 5.6.1
```

Ce chemin est une jonction vers:

```text
H:\Modding\Tools\Unreal
```

Registre Unreal:

```text
5.6.1-CSS -> H:\Modding\Tools\Unreal Engine - CSS 5.6.1
5.3.2-CSS -> H:/Modding/Tools/Unreal Engine - CSS
```

`Build.version` verifie:

```text
MajorVersion: 5
MinorVersion: 6
PatchVersion: 1
Changelist: 83
BranchName: ++5.6.1-CSS
```

Installateur utilise:

```text
SatisfactoryModding/UnrealEngine tag 5.6.1-css-83
```

Assets telecharges dans:

```text
H:\Modding\Satisfactory\Installers\UE-CSS-5.6.1
```

## Derniere compilation

Commande:

```powershell
$env:UE_USE_SYSTEM_DOTNET='1'
& 'H:\Modding\Tools\Unreal\Engine\Build\BatchFiles\Build.bat' FactoryEditor Win64 Development -Project='H:\Modding\Satisfactory\SatisfactoryModLoader\FactoryGame.uproject' -WaitMutex -NoHotReload
```

Resultat:

```text
exit=6
```

Logs dans le workspace Codex:

```text
C:\Users\paulo\Documents\Codex\Satisfactory\build_1.2_ue_css_561_20260615.log
C:\Users\paulo\Documents\Codex\Satisfactory\build_1.2_ue_css_561_errors_20260615.txt
```

## Bloqueur actuel

UnrealHeaderTool ne reconnait pas les specifiers suivants:

```text
FGServerRequest
FGServerRequestHandler
FGServerRequestPrivilegeLevel
```

Fichiers touches par l'erreur:

```text
Source\FactoryDedicatedClient\Public\RequestEmitters\FGClientAuthenticationRequester.h
Source\FactoryDedicatedClient\Public\RequestEmitters\FGClientStateRequester.h
Source\FactoryDedicatedClient\Public\RequestEmitters\FGClientDebugRequester.h
Source\FactoryDedicatedClient\Public\RequestEmitters\FGClientManagementRequester.h
Source\FactoryDedicatedClient\Public\RequestEmitters\FGClientSaveGameRequester.h
Source\FactoryDedicatedServer\Public\Controller\FGServerDebugController.h
Source\FactoryDedicatedServer\Public\Controller\FGServerSaveGameController.h
Source\FactoryDedicatedServer\Public\Controller\FGServerManagementController.h
Source\FactoryDedicatedServer\Public\Controller\FGServerStateController.h
Source\FactoryDedicatedServer\Public\Controller\FGServerAuthenticationController.h
```

Interpretation:

- Le probleme n'est plus l'absence de UE-CSS 5.6.1.
- Le prochain diagnostic doit porter sur le support UHT des specifiers `FGServerRequest*`.
- Chercher cote plugin UBT/UHT FactoryGame, macros/specifiers custom, ou patch non applique/registre UHT incomplet.

## Travail deja fait cote mods

- Inventaire des mods regenere dans le workspace Codex.
- 35 mods binaires mis a jour via SMR vers des releases compatibles Satisfactory 1.2 / SML `^3.12.0`.
- 36 mods prepares localement.
- `EveryBeltMaxSpeed` porte comme mod ContentLib data.
- `FicsitWiremod` corrige:
  - includes FactoryGame/UE courts remplaces par les chemins 1.2;
  - adaptation `CircuitryMapMarker` vers `FPlayerInfoHandle`;
  - adaptation `BreakRecipe::GetIngredients()` vers `UFGRecipe::GetIngredients(this, Recipe)`.
- La derniere compilation 5.6.1 ne rapporte plus d'erreur `FicsitWiremod` dans l'extrait.

## Mods encore bloques sans source/update exploitable

- `MK22k20`
- `ModularUI`
- `PneumaticFrackingMachine`

## Rapports utiles

Dans `C:\Users\paulo\Documents\Codex\Satisfactory`:

```text
PORTAGE_1.2_STATUS.md
MOD_PORTING_WORKLIST.md
installed_mods_inventory.csv
mod_porting_worklist.csv
smr_binary_update_repair_20260614_222557.csv
_bmad-output\implementation-artifacts\investigations\satisfactory-1-2-build-blocker-investigation.md
```

## Prochaine action

Diagnostiquer pourquoi UHT ne charge pas/ne reconnait pas les specifiers `FGServerRequest`, `FGServerRequestHandler` et `FGServerRequestPrivilegeLevel`, puis relancer `FactoryEditor` avec UE-CSS 5.6.1.
