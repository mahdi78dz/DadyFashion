DADYFASHION - PROJET ANDROID

Fonction :
- Ouvre https://vmi787209.contaboserver.net/phoneGap/cabmob/#dady
- Affichage immersif plein écran
- WebView sans publicité ajoutée par l'application
- Autorisation caméra Android et transfert contrôlé de l'autorisation caméra à votre domaine HTTPS
- Aucun accès caméra accordé à un autre domaine

CREER L'APK SANS ANDROID STUDIO (avec GitHub Actions)
1. Créez/connectez-vous à un compte sur https://github.com/
2. Créez un nouveau dépôt (repository), par exemple DadyFashion.
3. Décompressez cette archive ZIP sur votre PC.
4. Dans le dépôt GitHub, choisissez Add file > Upload files et téléversez le CONTENU du dossier DadyFashion (y compris le dossier .github).
   Si le dossier .github n'apparaît pas dans l'explorateur, activez l'affichage des fichiers/dossiers cachés ou utilisez Git.
5. Validez avec Commit changes.
6. Ouvrez l'onglet Actions du dépôt.
7. Choisissez "Build DadyFashion APK", puis Run workflow.
8. Attendez la fin du traitement (vert).
9. Ouvrez l'exécution terminée et téléchargez l'artefact "DadyFashion-debug-apk".
10. Décompressez l'artefact : app-debug.apk est le fichier à installer sur Android.

INSTALLATION
- Transférez app-debug.apk sur le téléphone.
- Ouvrez-le et autorisez l'installation depuis cette source si Android le demande.
- Au premier scan, autorisez l'accès à la caméra.

NOTES IMPORTANTES
- L'application n'ajoute aucune publicité. Si le site web lui-même affiche des publicités, elles resteront visibles.
- La caméra nécessite que le site utilise une API compatible (par exemple getUserMedia) et reste en HTTPS.
- Cette archive fournit le projet source et le workflow de compilation, pas un APK déjà compilé.
- Il s'agit d'un APK debug pour installation/test. Pour une diffusion publique durable, créer une version release signée avec une clé privée conservée en sécurité.
