# Installer CarboVelo

Il faut **DaVinci Resolve Studio 21** ou plus récent (les plugins Workflow Integration n'existent pas dans la version gratuite). On installe une seule fois : les versions suivantes arrivent toutes seules.

| | Télécharger |
|---|---|
| **Mac** (Apple Silicon et Intel) | [CarboVelo-Mac.pkg](https://github.com/antonycarbonera-web/carbovelo-releases/releases/latest/download/CarboVelo-Mac.pkg) |
| **Windows** | [CarboVelo-Windows.exe](https://github.com/antonycarbonera-web/carbovelo-releases/releases/latest/download/CarboVelo-Windows.exe) |

---

## Mac

L'installateur n'est pas encore signé par Apple : macOS le bloque au premier double-clic. C'est normal, voici comment l'ouvrir.

1. **Télécharge** `CarboVelo-Mac.pkg` (lien ci-dessus). Il arrive dans *Téléchargements*.
2. **Double-clique** dessus. macOS affiche « *CarboVelo-Mac.pkg* n'a pas été ouvert ». Clique **Terminé** (surtout pas « Placer dans la corbeille »).
3. Ouvre **Réglages Système > Confidentialité et sécurité** (menu Pomme, en haut à gauche de l'écran).
4. Descends jusqu'à la partie **Sécurité** : la ligne « *CarboVelo-Mac.pkg* a été bloqué pour protéger votre Mac » est là. Clique **Ouvrir quand même**, puis confirme avec ton mot de passe du Mac ou Touch ID, et encore **Ouvrir quand même**.
   - Sur macOS 14 Sonoma ou plus ancien, plus simple : **clic droit** (ou Ctrl + clic) sur le fichier > **Ouvrir** > **Ouvrir**.
5. L'installateur s'ouvre : **Continuer**, lis les conditions de l'alpha et clique **Accepter**, puis **Installer**, et ton mot de passe du Mac.
6. « CarboVelo est installé » : c'est bon, tu peux fermer.
7. Dans Resolve : menu **Workspace > Workflow Integrations > CarboVelo**. Si Resolve était déjà ouvert, quitte-le et relance-le d'abord.

Un guide rapide s'affiche au premier lancement.

**Si le bouton « Ouvrir quand même » n'apparaît pas**, ouvre l'app **Terminal** et colle cette ligne, puis Entrée, et recommence à l'étape 2 :

```
xattr -d com.apple.quarantine ~/Downloads/CarboVelo-Mac.pkg
```

**L'installateur dit qu'il ne trouve pas Resolve** : il faut DaVinci Resolve Studio installé normalement dans *Applications*.

---

## Windows

1. **Télécharge** `CarboVelo-Windows.exe` (lien ci-dessus). Si le navigateur prévient que le fichier n'est pas souvent téléchargé : **…** > **Conserver** (Edge) ou **Conserver quand même** (Chrome).
2. **Ferme Resolve**, puis double-clique sur le fichier.
3. Si Windows affiche « Windows a protégé votre ordinateur » : clique **Informations complémentaires**, puis **Exécuter quand même**.
4. Accepte la demande d'administrateur (**Oui**), accepte les conditions de l'alpha, puis **Suivant** jusqu'à **Terminer**.
5. Dans Resolve : menu **Workspace > Workflow Integrations > CarboVelo**.

Un guide rapide s'affiche au premier lancement.

---

## Mises à jour

Rien à faire : CarboVelo vérifie tout seul les nouvelles versions et les installe pendant une pause, ou à la prochaine ouverture. La version installée s'affiche dans le panneau **?** du plugin.

## Un souci ?

Bouton **signaler un souci** dans le bandeau ALPHA du plugin, ou écris directement à Antony.

## Désinstaller

- **Windows** : Paramètres > Applications > *CarboVelo (plugin DaVinci Resolve)* > Désinstaller.
- **Mac** : dans Terminal :
  ```
  sudo rm -rf "/Library/Application Support/Blackmagic Design/DaVinci Resolve/Workflow Integration Plugins/com.carbo.carbovelo" && sudo pkgutil --forget com.carbo.carbovelo
  ```
