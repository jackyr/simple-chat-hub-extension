<p align="center">
  <img src="assets/logo.svg" width="72" height="72" alt="Logo de Simple Chat Hub">
</p>

# Simple Chat Hub

**Posez une fois. Recoupez plusieurs IA.**

[Site web](https://chathub.aipilot.cc/?lang=fr) · [Questions fréquentes](https://chathub.aipilot.cc/faq?lang=fr) · [Commentaires](https://chathub.aipilot.cc/feedback?lang=fr) · [Historique des versions](https://chathub.aipilot.cc/changelog?lang=fr)

[English](README.md) · [简体中文](README_CN.md) · [繁體中文](README_TW.md) · [Español](README_ES.md) · [Русский](README_RU.md) · **[Français](README_FR.md)** · [Deutsch](README_DE.md) · [Português](README_PT_BR.md) · [日本語](README_JA.md) · [한국어](README_KO.md)

Simple Chat Hub réunit côte à côte, dans une fenêtre, les sites de ChatGPT, Gemini, Claude, DeepSeek, Doubao, Kimi et d’autres plateformes d’IA. Écrivez votre question une fois dans le champ commun : chaque plateforme répond. Utilisez ensuite Synthétiser les réponses : une IA lit toutes les réponses et vous dit sur quoi elles s’accordent, où elles divergent et quelle est la conclusion.

SCH utilise le site de chaque plateforme et les comptes sur lesquels vous êtes déjà connecté. Aucune clé API ni compte Simple Chat Hub n’est nécessaire.

![Simple Chat Hub avec ChatGPT, Gemini et DeepSeek répondant côte à côte à la même question de voyage, et ChatGPT synthétisant les réponses dans la colonne de synthèse](screenshots/workspace-writing-fr.png)

Interface réelle du produit

## Quelques façons de l’utiliser

- **Apprendre un nouveau concept.** Lisez plusieurs explications et exemples côte à côte, puis poursuivez là où c’est le mieux expliqué.
- **Rechercher et analyser des documents.** Confiez le même document à plusieurs IA, puis utilisez Synthétiser les réponses pour dégager les points d’accord et ce qui reste à vérifier.
- **Résoudre un problème technique.** Comparez différentes approches et approfondissez-en une.

## Fonctionnalités

- **Une question, des réponses côte à côte.** Envoyez la même question à toutes les plateformes de l’espace actuel ; les réponses s’affichent côte à côte, sur les pages mêmes des plateformes. Joignez des fichiers en les sélectionnant, en les collant ou en les faisant glisser.
- **Synthétiser les réponses.** Choisissez une plateforme pour réunir toutes les réponses en une conclusion, avec les points d’accord, les désaccords et les points de vigilance. Comparez en anonyme et continuez la conversation dans la synthèse.
- **Des conversations indépendantes.** Chaque plateforme conserve son propre contexte : vous pouvez poursuivre sur n’importe laquelle.
- **Un espace par tâche.** Enregistrez des combinaisons de plateformes pour apprendre, analyser ou développer, et changez d’espace au clavier. Jusqu’à 8 colonnes, plusieurs onglets par colonne, largeurs réglables.
- **Bibliothèque et optimisation des prompts.** Insérez vos instructions enregistrées en un clic et reformulez votre idée plus clairement.
- **Captures longues.** Enregistrez une conversation complète d’une plateforme en image longue, pour la lire sur ordinateur ou sur mobile.
- **Conversations enregistrées.** Enregistrez les liens des conversations en cours, la disposition et la dernière synthèse, puis rouvrez le tout en un clic.
- **Liens de lancement.** Ouvrez Hub avec une question depuis Alfred, Raycast ou un autre lanceur, pour l’envoyer automatiquement ou simplement la préremplir.
- **Autres détails.** Plus de 30 plateformes d’IA du monde entier intégrées, et des sites personnalisés. Raccourcis personnalisés, thèmes clair et sombre, 10 langues d’interface.

## Application de bureau

Les mêmes fonctionnalités que l’extension, avec en plus :

- **Raccourci global :** appuyez sur ⌥⇧Space (Alt+Shift+Space sous Windows et Linux) depuis n’importe quelle application pour l’afficher ou la masquer.
- **Sa propre fenêtre :** aucun onglet de navigateur nécessaire ; fermez la fenêtre et l’application reste disponible dans la barre des menus ou la zone de notification.
- **Chargement et connexion** L’application de bureau ouvre chaque site directement. Le chargement et la connexion sont généralement plus fiables.

[Télécharger l’application de bureau (Windows / macOS / Linux)](https://chathub.aipilot.cc/?lang=fr#download)

## Installation

**Application de bureau** · Windows / macOS / Linux

[Télécharger](https://chathub.aipilot.cc/?lang=fr#download) · [GitHub Releases](https://github.com/jackyr/simple-chat-hub-extension/releases)

Les programmes d’installation pour macOS et Windows ne sont actuellement pas signés avec un certificat de développeur, et la version macOS n’a pas été notarisée par Apple. Lors de la première installation ou ouverture, le système peut indiquer qu’il ne peut pas vérifier le développeur ou l’éditeur. Téléchargez les programmes d’installation depuis la page de téléchargement officielle ou la section GitHub Releases du projet. Sur macOS, ouvrez le fichier DMG et déplacez l’application dans Applications. Si la première ouverture est bloquée, assurez-vous que la source du téléchargement est fiable, puis ouvrez Réglages Système → Confidentialité et sécurité. Dans Sécurité, choisissez Ouvrir quand même, confirmez l’ouverture et authentifiez-vous si demandé.

Installez l’extension depuis la boutique officielle de votre navigateur :

- [Chrome Web Store](https://chromewebstore.google.com/detail/dpfkgaedamhcmkkgeiajeggihmfjhhlj)
- [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/simple-chat-hub/plaobjkecadfmaglmhdaolohmckjgnom)
- [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/simple-chat-hub/)

Pour une installation hors ligne, téléchargez un paquet depuis la [liste des fichiers du dépôt](https://github.com/jackyr/simple-chat-hub-extension) : `.crx.zip` pour Chrome / Edge ou `.xpi.zip` pour Firefox. Décompressez l’archive avant l’installation. L’installation manuelle dépend des restrictions du navigateur et du système d’exploitation ; les boutiques officielles sont recommandées.

## Premiers pas

1. Après l’installation, cliquez sur l’icône Simple Chat Hub dans la barre d’outils du navigateur (épinglez-la pour y accéder facilement).
2. Connectez-vous aux plateformes nécessaires dans leurs colonnes. Si une plateforme ne parvient pas à se connecter dans sa colonne, cliquez sur l’icône d’indication de son onglet, connectez-vous dans un nouvel onglet et revenez.
3. Posez votre question dans le champ commun et lisez les réponses côte à côte ; pour obtenir une conclusion, ouvrez Synthétiser les réponses dans la barre latérale.

L’extension est gratuite. Chaque plateforme définit ses comptes, abonnements, quotas et exigences réseau. Le remplissage et l’envoi automatiques dépendent de la page web de chaque plateforme ; après une refonte, un envoi manuel peut être temporairement nécessaire, le temps que nous adaptions la compatibilité par des mises à jour de configuration. L’envoi de pièces jointes dépend aussi de la plateforme. La synthèse est produite par la plateforme que vous choisissez : vérifiez les conclusions importantes.

## Ouvrir Hub depuis Alfred ou un autre lanceur

1. Survolez l’espace souhaité dans la barre latérale et choisissez **Copier le lien de lancement** dans son menu.
2. Collez le lien dans l’action d’ouverture d’URL du lanceur. Il contient déjà l’adresse de Hub propre à votre installation et les plateformes sélectionnées.
3. Configurez le lanceur pour remplacer `{query}` par la question, encodée une seule fois pour une URL, et ouvrir un **nouvel onglet** dans le navigateur et le profil où l’extension est installée.
4. Le lien copié contient `send=1` pour envoyer la question lorsque les plateformes sont prêtes. Supprimez `send=1` pour remplir le champ partagé sans envoyer la question.

Utilisez votre propre lien copié : les adresses des extensions varient selon le navigateur, le profil et la méthode d’installation. Consultez la [FAQ du site web](https://chathub.aipilot.cc/faq?lang=fr#launch-link) pour en savoir plus.

## Plateformes

Les plateformes intégrées comprennent notamment ChatGPT, Gemini, Claude, DeepSeek, Copilot, Grok, Perplexity, Qwen, Kimi, Doubao, Yuanbao, Mistral, Meta et Z.ai. Vous pouvez aussi ajouter des sites personnalisés dans les paramètres.

L’extension prend actuellement en charge toutes les plateformes intégrées. Les paramètres de confidentialité du navigateur ou les changements de règles de connexion des sites peuvent perturber le chargement ou la connexion.

[Voir les plateformes prises en charge et les problèmes connus](https://chathub.aipilot.cc/platforms?lang=fr)

## Données et confidentialité

Vos données personnelles, notamment vos espaces, votre bibliothèque de prompts et vos liens vers des conversations enregistrées, sont stockées localement. Les questions et pièces jointes sont envoyées aux plateformes d’IA que vous choisissez.

Synthétiser les réponses lit localement les réponses des plateformes et les envoie directement à la plateforme que vous choisissez pour la synthèse, sans jamais passer par les serveurs de Simple Chat Hub.

Nous utilisons Google Analytics pour recueillir anonymement des statistiques de base sur l’utilisation de l’interface (comme les clics sur les boutons et les raccourcis clavier) et les erreurs, afin d’améliorer le produit.

Lorsque vous optimisez un prompt, le texte saisi est envoyé aux serveurs de Simple Chat Hub pour traitement. Nous ne collectons ni ne conservons ce texte.

[Qui reçoit les réponses à synthétiser ?](https://chathub.aipilot.cc/faq?lang=fr#summary) · [Quelles données SCH collecte-t-il ?](https://chathub.aipilot.cc/faq?lang=fr#privacy)

## Commentaires

Signalez un problème ou proposez une amélioration via la [page de commentaires](https://chathub.aipilot.cc/feedback?lang=fr) ou [GitHub Issues](https://github.com/jackyr/simple-chat-hub-extension/issues). Pour un rapport de bogue, indiquez la plateforme, le navigateur, la version de l’extension et les étapes permettant de reproduire le problème.

## Dons

Le développement et la maintenance demandent du travail. Si cette extension vous plaît ou vous est utile, offrez-moi un café !

| [Buy Me A Coffee](https://buymeacoffee.com/jackyrao)                                                                          | [PayPal](https://paypal.me/jackyrao)                                                                             | WeChat                                                  |
| ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| <a href="https://buymeacoffee.com/jackyrao" target="_blank"><img src="qrcodes/bmc.png" width="200" alt="Buy Me A Coffee"></a> | <a href="https://paypal.me/jackyrao" target="_blank"><img src="qrcodes/paypal.png" width="200" alt="PayPal"></a> | <img src="qrcodes/wechat.png" width="200" alt="WeChat"> |

## Donateurs

Merci aux personnes qui soutiennent le projet ! Votre soutien contribue à le faire vivre.

[Voir la liste des donateurs](DONORS.md)
