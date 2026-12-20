# Intersection Marking Tool (NodeMarkup)

**Intersection Marking Tool** est un outil pour *Cities: Skylines 1* qui permet de créer et de personnaliser rapidement les marquages routiers : lignes, lignes d'arrêt, passages piétons et remplissages au sol, directement sur les intersections et les routes.

> Version fournie : **1.15.1**, compatible avec le jeu **1.21.2-f5**.
> Archive prête à l'emploi : [`dist/IntersectionMarkingTool-1.15.1-1.21.2-f5.zip`](dist/IntersectionMarkingTool-1.15.1-1.21.2-f5.zip).

## À quoi sert le mod ?

Le mod sert **uniquement à la décoration et à l'esthétique** : il dessine les marquages que vous choisissez, mais il **ne modifie pas le comportement des véhicules**.

Concrètement, si vous tracez une flèche, une ligne ou un passage piéton sur une voie, les voitures qui sont déjà sur cette voie **ne seront pas obligées de suivre ce marquage** : l'IA du jeu choisit toujours sa voie et son itinéraire normalement. Le mod ne peut pas dire « passe par là » à un véhicule.

> Pour forcer un véhicule à emprunter une voie ou à tourner dans une direction (connexions de voies, interdictions de tourner, itinéraires), utilisez un mod de gestion du trafic comme **Traffic Manager: President Edition (TMPE)**. Intersection Marking Tool rend seulement la route plus jolie, il ne gère pas la circulation.

Concrètement, il permet de :

- tracer des **lignes** (continues, pointillées, doubles, obliques, etc.) et des **lignes d'arrêt** ;
- ajouter des **passages piétons** de différents modèles (zèbre, damier, échelle, décalcomanies…) ;
- ajouter des **remplissages** au sol (asphalte, herbe, gravier, dallage, décalcomanies…) ;
- choisir la **couleur** de chaque élément avec une palette ou des valeurs RGBA ;
- créer des **modèles (templates)** réutilisables et définir le style par défaut pour chaque catégorie ;
- regrouper les templates et les lignes, copier/coller des styles d'une intersection à l'autre ;
- déplacer une intersection avec **Move It!** sans avoir à redessiner les marquages : ils se recalculent automatiquement.

Les marquages ne comptent pas comme des objets dans le jeu : ils n'ont donc **aucun impact sur les limites de jeu** et très peu d'impact sur les performances. Le mod peut être désactivé à tout moment sans casser vos sauvegardes.

Langues disponibles : anglais, français, allemand, espagnol, russe, italien, polonais, japonais, coréen, chinois, brésilien, portugais, néerlandais, finnois, tchèque, slovaque, roumain, turc, ukrainien, indonésien et d'autres (traductions via Crowdin).

## Prérequis

- *Cities: Skylines 1* version **1.21.2-f5** (le mod est fourni pour cette version).
- **Harmony 2.0** (`CitiesHarmony.API`) : la DLL est incluse dans l'archive, mais le mod *Harmony 2.0* doit être actif dans le jeu.
- **UnifiedUILib** et **MoveItIntegration** : DLL également incluses dans l'archive.
- Aucun abonnement Steam Workshop n'est nécessaire : le mod s'installe manuellement.

## Installation manuelle (sans Steam / sans Workshop)

Si vous utilisez le lanceur Paradox ou une installation où le Workshop est désactivé, procédez ainsi :

1. **Fermez complètement le jeu et le lanceur.**

2. Ouvrez le dossier des mods :
   - **Windows** : appuyez sur `Win + R`, collez `%LOCALAPPDATA%\Colossal Order\Cities_Skylines\Addons\Mods` et validez ;
   - **Linux** : `~/.local/share/Colossal Order/Cities_Skylines/Addons/Mods` ;
   - **macOS** : `~/Library/Application Support/Colossal Order/Cities_Skylines/Addons/Mods`.
   
   Créez les dossiers `Addons` puis `Mods` s'ils n'existent pas encore.

3. S'il reste une ancienne version, supprimez le dossier `IntersectionMarkingToolStable` présent dans `Mods`. Si le mod avait aussi été installé via le Steam Workshop, désabonnez-vous-en pour éviter deux versions concurrentes.

4. Décompressez l'archive fournie **dans** ce dossier `Mods`. Vous devez obtenir cette structure :

   ```
   ...\Addons\Mods\
       IntersectionMarkingToolStable\
           IntersectionMarkingTool.dll
           IntersectionMarkingTool.API.dll
           CitiesHarmony.API.dll
           UnifiedUILib.dll
           MoveItIntegration.dll
           System.Xml.Linq.dll
           Localize\        ← fichiers de traduction (.resx)
   ```

   Il est important de garder le dossier `IntersectionMarkingToolStable` et le sous-dossier `Localize` : sinon les traductions ne chargeront pas.

5. Relancez le jeu. Dans le menu principal, ouvrez **Gestionnaire de contenu → Mods**, cochez **Intersection Marking Tool 1.15.1** et redémarrez le jeu si le bouton *Redémarrer* s'affiche.

6. Le mod est actif quand l'outil de marquage apparaît dans l'onglet **Routes** (en bas de l'interface), à côté des autres outils de construction.

## Première utilisation

1. Sélectionnez l'outil **Intersection Marking Tool** dans l'onglet Routes.
2. Cliquez sur une intersection ou sur un segment de route : le panneau du mod s'ouvre.
3. Choisissez une catégorie (lignes, lignes d'arrêt, passages piétons, remplissages), puis un style.
4. Ajustez la couleur, la largeur, le décalage, etc., puis appliquez.
5. Enregistrez vos styles favoris comme **modèles** pour les réutiliser ailleurs.

Si vous déplacez l'intersection avec *Move It!*, les marquages suivent automatiquement.

## Désinstaller / désactiver

Décochez simplement le mod dans le **Gestionnaire de contenu**, fermez le jeu et supprimez le dossier `IntersectionMarkingToolStable`. Vos marquages restent enregistrés dans la sauvegarde : vous pouvez réinstaller le mod plus tard sans les perdre.

## Dépannage

| Symptôme | Solution |
|---|---|
| Le mod n'apparaît pas dans le Gestionnaire de contenu | Vérifiez que le dossier s'appelle bien `IntersectionMarkingToolStable` et qu'il contient `IntersectionMarkingTool.dll` directement dedans (pas un dossier imbriqué en plus). |
| Message « la version du jeu est plus récente que le mod » | Vous utilisez une version de jeu plus récente que 1.21.2-f5 : cette archive est compilée pour 1.21.2-f5. |
| Le mod se charge mais rien ne s'affiche | Vérifiez que *Harmony 2.0* est activé et que les DLL `UnifiedUILib.dll` et `CitiesHarmony.API.dll` sont bien dans le dossier du mod. |
| Les traductions sont absentes | Le dossier `Localize` avec les fichiers `.resx` doit être présent dans `IntersectionMarkingToolStable`. |
| J'ai dessiné une flèche sur une voie mais les voitures ne la suivent pas | C'est normal : le mod est purement visuel. Utilisez TMPE pour imposer les mouvements et les connexions de voies. |
| Erreur au chargement d'une ville avec d'anciens modèles | Réinstallez cette version 1.15.1 : le patch de chargement des assets a été corrigé pour la 1.21.2. |

En cas de problème, joignez le fichier `output_log.txt` du jeu (`Cities_Data\Logs` ou `%LOCALAPPDATA%\Colossal Order\Cities_Skylines\Logs`) à votre signalement sur le [GitHub du projet](https://github.com/MacSergey/NodeMarkup/issues).

---

*Mod original créé par MacSergey. Cette version 1.15.1 est une adaptation communautaire pour Cities: Skylines 1 v1.21.2-f5.*
