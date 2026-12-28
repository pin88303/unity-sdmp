# Migration Unity 2019.4 vers Unity 6 LTS

Cette procédure migre le projet de Unity 2019.4.19f1 vers Unity 6 LTS via Unity 2022.3 LTS. Le passage intermédiaire facilite la correction des anciennes APIs, des packages URP et des fichiers de projet.

## Principe de sécurité

- Ne jamais migrer directement le projet principal.
- Travailler sur une branche Git dédiée.
- Exécuter chaque étape jusqu'à compilation correcte avant de continuer.
- Commiter après chaque migration réussie.
- Conserver Unity 2019.4.19f1 jusqu'à la validation finale.

## Versions recommandées

1. Version actuelle : Unity 2019.4.19f1.
2. Version intermédiaire : Unity 2022.3 LTS, par exemple la dernière mise à jour disponible.
3. Cible finale : Unity 6 LTS, idéalement Unity 6.3 LTS si disponible et compatible avec les plugins.

Les plugins tiers peuvent imposer des versions plus anciennes. Vérifier leur compatibilité avant la migration.

## 1. Sauvegarder le projet

Depuis la racine du projet :

```bash
cd "$HOME/git/unity-sdmp"
git status
git switch -c migration/unity-2022-then-unity-6
git add -A
git diff --cached --stat
git commit -m "Save project before Unity migration"
```

Ne pas supprimer les fichiers `Library/` depuis l'arborescence Git avant d'avoir confirmé que ces fichiers ne sont pas suivis.

## 2. Vérifier les fichiers Unity ignorés

Avant la première migration, vérifier que les dossiers générés sont bien ignorés :

```bash
cat .gitignore
```

Les dossiers généralement ignorés sont :

```text
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
Logs/
UserSettings/
MemoryCaptures/
```

Ne pas supprimer ni commiter les dossiers de cache Unity générés pendant l'ouverture du projet.

Comme le dépôt contient déjà des fichiers sous `Library/`, retirer ces dossiers suivis de l'index Git sans les supprimer du disque :

```bash
cd "$HOME/git/unity-sdmp"
git rm -r --cached --ignore-unmatch Library/ Temp/ obj/ Logs/ UserSettings/ MemoryCaptures/

git diff --cached --quiet || git commit -m "Remove generated Unity cache directories"
```

Cette opération ne supprime les dossiers que du suivi Git. Unity peut les reconstruire automatiquement lors de la prochaine ouverture.

Vérifier ensuite que les caches sont ignorés :

```bash
git check-ignore -v Library/LibraryFormatVersion.txt 2>/dev/null || true
git ls-files Library Temp obj Logs UserSettings MemoryCaptures
```

La dernière commande ne doit afficher aucun fichier suivi.

## 3. Nettoyer une copie locale

Le nettoyage peut être effectué après avoir créé la branche Git. Unity peut reconstruire les dossiers supprimés :

```bash
cd "$HOME/git/unity-sdmp"
rm -rf Library Temp obj Logs UserSettings
```

Ne pas supprimer `Assets/`, `Packages/`, `ProjectSettings/` ou `Project/`.

## 4. Installer Unity 2022.3 LTS

Installer Unity 2022.3 LTS avec Unity Hub.

Modules recommandés selon les plateformes utilisées :

- Linux Build Support
- Windows Build Support
- Android Build Support si nécessaire
- Mono ou IL2CPP selon les plateformes concernées
- Documentation

Noter le numéro exact de la version installée. Elle sera de la forme `2022.3.xxf1`.

## 5. Ouvrir avec Unity 2022.3 LTS

Ouvrir le projet depuis Unity Hub, ou lancer l'éditeur en ligne de commande :

```bash
"$HOME/Unity/Hub/Editor/2022.3.XXf1/Editor/Unity" \
  -projectPath "$HOME/git/unity-sdmp"
```

Remplacer `2022.3.XXf1` par la version réellement installée.

Accepter la migration uniquement après avoir sauvegardé la branche Git.

## 6. Première migration vers 2022.3

Unity peut demander de mettre à jour les packages ou les paramètres du projet.

Dans Unity :

1. Attendre la fin de l'import initial.
2. Ouvrir **Window > Package Manager**.
3. Vérifier les packages installés.
4. Mettre à jour les packages compatible avec 2022.3.
5. Ouvrir toutes les scènes principales via **Assets > Open Scene**.
6. Exécuter **Window > General > Console** pour lire les erreurs.

Packages à vérifier particulièrement :

- Universal Render Pipeline
- Core RP Library
- Shader Graph
- TextMesh Pro
- Timeline
- Test Framework
- IDE packages

Ne pas supprimer un package si son import échoue avant d'avoir identifié son nom et ses dépendances dans la Console.

## 7. Résoudre les erreurs de migration

Priorité aux erreurs bloquantes :

1. Erreurs de compilation C#.
2. Packages incompatibles ou en erreur.
3. Shaders URP ou erreurs de rendu.
4. Scripts obsolètes.
5. Problèmes de sérialisation des scènes ou des prefab.

Lister les scripts utilisant les anciennes APIs avant modification :

```bash
cd "$HOME/git/unity-sdmp"
rg -n "FindObjectOfType|SendMessage|OnLevelWasLoaded|UnityEngine\.Experimental|UnityEngine\.Networking|\bWWW\b" Assets --glob '*.cs'
```

Corriger les sources une catégorie à la fois, puis relancer Unity et recompresser les assets si demandé.

## 8. Valider Unity 2022.3

Validation minimale :

- Projet ouvert sans erreur de compilation.
- Toutes les scènes principales chargées.
- Interface utilisateur lisible.
- Inputs clavier, souris et contrôleur fonctionnels.
- Sons et musiques jouables.
- Animations déclenchées correctement.
- Build Windows ou Linux fonctionnelle.
- Sauvegarde et chargement testés si disponibles.
- Lancement depuis une build hors éditeur testé.

La procédure de build en ligne de commande sera ajoutée après confirmation de la plateforme cible.

Lorsque la migration est validée :

```bash
cd "$HOME/git/unity-sdmp"
git add -A
git diff --cached --stat
git commit -m "Migrate project to Unity 2022.3 LTS"
```

Ne pas commiter `Library/` ou les fichiers générés.

## 9. Installer Unity 6 LTS

Dans Unity Hub :

1. Installer Unity 6 LTS.
2. Reprendre les modules nécessaires.
3. Noter la version exacte.

Unity 6 utilise également les éléments modernes du package URP. Les anciennes données doivent être vérifiées avant tout remplacement massif de shaders.

## 10. Nettoyer pour Unity 6

Depuis la branche validée en 2022.3 :

```bash
cd "$HOME/git/unity-sdmp"
rm -rf Library Temp obj Logs UserSettings
```

Conserver une copie Git du projet de 2022.3 comme point de rollback.

## 11. Ouvrir avec Unity 6 LTS

```bash
"$HOME/Unity/Hub/Editor/6000.X.Xf1/Editor/Unity" \
  -projectPath "$HOME/git/unity-sdmp"
```

Remplacer `6000.X.Xf1` par la version réellement installée.

Sur Linux, une ancienne dépendance peut avoir été retirée. Unity 2019 ne nécessite pas l'ajout du dossier legacy à Unity 2022 ou Unity 6.

## 12. Migration Unity 6

Dans Unity :

1. Attendre la migration des assets.
2. Ouvrir **Edit > Project Settings**.
3. Vérifier Graphics, Quality, URP, Input System et Player.
4. Recompiler tous les scripts.
5. Mettre à jour les packages proposés par Unity.
6. Exécuter l'outil de migration des API si proposé.
7. Tester les scènes une par une.

Zones à surveiller :

- API de recherche d'objets : `FindObjectOfType` vers les variantes modernes si nécessaire.
- Paramètres URP globales et RenderGraph.
- Shaders URP personnalisés.
- TextMesh Pro.
- Text Animator.
- iTween.
- Bezier Solution.
- UI Extensions.
- Plugins natifs et DLL tierces.

## 13. Moderniser le code avec prudence

Ne pas lancer automatiquement une migration globale sans sauvegarde. Migrer les sources selon les catégories suivantes :

- API obsolètes signalées par le compilateur.
- Packages remplacés ou incompatibles.
- Ouvrages Unity dépréciés dans le rendu URP.
- APIs de recherche d'objets de portée ou coût anormal.
- Gestion moderne de l'asynchronisme ou des entrées uniquement si nécessaire.

Le comportement du jeu doit être testé après chaque catégorie.

## 14. Validation finale Unity 6

- Exécuter une compilation complète.
- Ouvrir toutes les scènes.
- Vérifier les builds Desktop.
- Vérifier les plateformes déjà prises en charge.
- Vérifier les paramètres qualité et résolution.
- Vérifier les performances et les erreurs GPU.
- Comparer les captures d'écran avec la version 2022.3 si possible.
- Conserver un log de compilation.

## 15. Validation en ligne de commande

Après l'installation d'un éditeur moderne, lancer une compilation batch avec son chemin exact :

```bash
"$HOME/Unity/Hub/Editor/2022.3.XXf1/Editor/Unity" \
  -batchmode -nographics -quit \
  -projectPath "$HOME/git/unity-sdmp" \
  -logFile /tmp/unity-2022.3.log
```

Pour Unity 6 :

```bash
"$HOME/Unity/Hub/Editor/6000.X.Xf1/Editor/Unity" \
  -batchmode -nographics -quit \
  -projectPath "$HOME/git/unity-sdmp" \
  -logFile /tmp/unity-6.log
```

Rechercher les erreurs dans les journaux :

```bash
grep -nEi "(^| )(error CS[0-9]+|fatal|failed|exception)|error:" /tmp/unity-2022.3.log | head -100
grep -nEi "(^| )(error CS[0-9]+|fatal|failed|exception)|error:" /tmp/unity-6.log | head -100
```

## 16. Commit final

Après validation complète :

```bash
cd "$HOME/git/unity-sdmp"
git add -A
git diff --cached --stat
git commit -m "Complete migration to Unity 6 LTS"
git push -u origin migration/unity-2022-then-unity-6
```

N'effectuer le merge dans `main` qu'après validation fonctionnelle hors éditeur.
