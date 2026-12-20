# Intersection Marking Tool (NodeMarkup) — version 1.15.1

Mod « Intersection Marking Tool » (auteur original : MacSergey), adapté pour **Cities: Skylines 1 v1.21.2-f5**.

## Pourquoi la version 1.15 n'était plus compatible

Le jeu installé est en **1.21.2-f5** (`APPLICATION_VERSION_A/B/C = 1/21/2`, build `5`). Le code du mod 1.15 contenait deux blocages liés à la version :

1. **Version de jeu attendue trop ancienne** : `IMT/Mod.cs` déclarait
   `RequiredGameVersion => new Version(1, 21, 1, 5)`. Le mod affichait donc
   « le jeu est plus récent que le mod » / avertissement de version, alors que
   le code compilait déjà contre les DLL 1.21.2.
2. **Patch Harmony du chargement des assets obsolète** : `LoadingManagerLoadCustomContentTranspiler`
   utilisait des index de variables IL codés en dur (`47`, `54`, `55`) de la
   version 1.21.1. Dans la 1.21.2, la machine à états
   `LoadingManager.<LoadCustomContent>c__Iterator5.MoveNext` contient de
   nouvelles variables ( ExpansionBitMask, RaceTeamInfo, ParadeGroupInfo,
   EventInfo ), donc les bons index sont maintenant **50** (GameObject),
   **57** (NetInfo) et **61** (booléen). Sans cela, les modèles de marquage
   sauvegardés comme assets ne se chargeaient plus.

Les autres patchs (NetManager / NetNode / NetSegment, ToolController,
GameKeyShortcuts, etc.) ont été vérifiés : leurs signatures et index IL
existent toujours dans `Assembly-CSharp.dll` de la 1.21.2-f5.

### Correction appliquée

- `RequiredGameVersion` passe à **1.21.2.5**.
- Index IL du patch de chargement d'assets mis à jour (50 / 57 / 61).
- Version du mod passe à **1.15.1** (avec message « What's new » associé).

Résultat compilé fourni : [`dist/IntersectionMarkingTool-1.15.1-1.21.2-f5.zip`](dist/IntersectionMarkingTool-1.15.1-1.21.2-f5.zip).

---

## Installation manuelle (Windows)

Le lanceur Paradox désactive souvent le Workshop pour Cities: Skylines 1.
Installez donc le mod à la main :

1. **Fermez complètement le jeu et le lanceur.**
2. Ouvrez le dossier des mods :
   - appuyez sur `Win + R`, collez `%LOCALAPPDATA%\Colossal Order\Cities_Skylines\Addons\Mods` et validez ;
   - créez les dossiers `Addons` puis `Mods` s'ils n'existent pas.
3. Supprimez l'ancien dossier du mod s'il existe :
   `IntersectionMarkingToolStable` (et, si vous l'aviez installé via le Steam Workshop,
   désabonnez-vous de « Intersection Marking Tool » pour éviter les doublons).
4. Décompactez le zip fourni **à l'intérieur** de `...\Addons\Mods`. Vous devez obtenir :

   ```
   ...\Addons\Mods\IntersectionMarkingToolStable\
       IntersectionMarkingTool.dll
       IntersectionMarkingTool.API.dll
       CitiesHarmony.API.dll
       UnifiedUILib.dll
       MoveItIntegration.dll
       System.Xml.Linq.dll
       Localize\  (fichiers .resx de traduction)
   ```

5. Relancez le jeu, allez dans **Gestionnaire de contenu → Mods**, cochez
   **Intersection Marking Tool 1.15.1** puis redémarrez le jeu si demandé.
6. Vérifiez qu'il n'y a plus d'avertissement « version du jeu / du mod »
   dans la liste des mods. Le bouton d'outil « marquage » apparaît dans
   l'onglet Routes.

> Vos villes et marquages existants sont conservés : le format de sauvegarde
> n'a pas changé.

### Dépendances

Les DLL nécessaires sont déjà incluses dans le zip. Installez tout de même
**Harmony 2.0** (`CitiesHarmony.API`) et **UnifiedUILib** depuis le Workshop
si le mod ne s'active pas : ce sont des prérequis utilisés par le code.

### Désinstallation

Décochez le mod dans le Gestionnaire de contenu, fermez le jeu, puis supprimez
le dossier `IntersectionMarkingToolStable`. Les marquages déjà placés restent
visibles dans la ville (ils sont stockés dans la sauvegarde).

---

## Compiler depuis les sources

Prérequis :

- [SDK .NET](https://dotnet.microsoft.com/download) (8.0 ou plus récent) ;
- Visual Studio Build Tools ou le SDK .NET fournit MSBuild ;
- les DLL du jeu (`Assembly-CSharp.dll`, `ColossalManaged.dll`, `ICities.dll`,
  `UnityEngine.dll`) dans `Cities_Data\Managed` ;
- le sous-module `ModsCommon` :

  ```powershell
  git submodule update --init --recursive
  ```

Remplacez `<chemin>\Cities_Data\Managed` par votre chemin réel (ex. :
`D:\SteamLibrary\steamapps\common\Cities_Skylines\Cities_Data\Managed`) :

```powershell
dotnet restore IMT\IntersectionMarkingTool.csproj -p:ManagedDLLPath="<chemin>\Cities_Data\Managed"
dotnet build  IMT\IntersectionMarkingTool.csproj -c "Stable Release" -p:ManagedDLLPath="<chemin>\Cities_Data\Managed"
```

Sortie : `IMT\bin\Stable Release\net35\`. La cible `DeployToLocal` du projet
copie automatiquement le résultat dans
`%LOCALAPPDATA%\Colossal Order\Cities_Skylines\Addons\Mods\IntersectionMarkingToolStable`.
Attention : la configuration `Stable Release` copie aussi les fichiers dans le
dossier Workshop local (`...\workshop\content\255710\2140418403`) ; utilisez
`Stable Debug` si vous ne voulez pas écraser ce dossier.

Pour régénérer le zip de distribution, compressez le contenu de
`IMT\bin\Stable Release\net35\` dans un dossier racine
`IntersectionMarkingToolStable\`.
