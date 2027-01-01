# Dailens

[简体中文](../../README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md)

**Tenez votre journal, notez vos idées et préparez votre journée du lendemain dans ChatGPT ou WorkBuddy.** Dailens relie chaque idée tirée de votre journal au passage d’origine. Des semaines plus tard, vous pouvez retrouver vos propres mots et voir ce que l’idée est devenue.

[Télécharger pour ChatGPT](https://raw.githubusercontent.com/MakeABit-AI/Dailens/main/Dailens-1.2.1-ChatGPT.zip) · [Télécharger pour WorkBuddy](https://raw.githubusercontent.com/MakeABit-AI/Dailens/main/Dailens-1.2.1-WorkBuddy.zip) · **v1.2.1** · Gratuit pour un usage personnel non commercial

## Commencez par quelques mots dans votre journal

> Note ceci dans mon journal et garde aussi la dernière phrase comme idée.
>
> Aujourd’hui, j’ai écouté la pluie un moment près de la fenêtre. Ça m’a fait du bien. J’aimerais enregistrer le bruit de la pluie pour l’écouter en écrivant.

Dailens conserve le texte intégral dans votre journal. Il enregistre aussi la dernière phrase à part, avec un lien vers l’entrée d’origine. Vous pouvez ensuite reprendre le fil à votre rythme.

| Pour… | Essayez de demander… |
| --- | --- |
| Retrouver l’origine d’une idée | Qu’ai-je écrit dans mon journal le jour où j’ai eu l’idée d’enregistrer la pluie ? |
| Lancer un projet | Fais de cet enregistrement un petit projet. Ce week-end, j’aimerais commencer par enregistrer une minute de pluie. |
| Revoir votre planning | J’ai mal dormi. Réorganise ma journée en indiquant l’heure de début et de fin de chaque tâche. |
| Faire le point sur la semaine | Qu’ai-je accompli cette semaine ? Qu’est-ce qui m’a redonné de l’énergie ? |
| Dresser votre bilan personnel du mois | Quels progrès ai-je faits vers mes objectifs ce mois-ci ? Quels moments m’ont apporté de la joie ? |

Vous pouvez modifier le bilan du jour et le programme avant de les enregistrer. Répondez `确认` (« Je confirme ») uniquement si vous approuvez l’aperçu affiché. Pour suspendre le suivi des revenus et des dépenses, écrivez `先不记收支`.

## Choisissez votre version

| | ChatGPT | WorkBuddy |
| --- | --- | --- |
| Pour quel usage ? | Consulter et modifier les mêmes données sur téléphone et sur ordinateur | Travailler principalement sur votre ordinateur |
| Prérequis | ChatGPT ou Codex avec les autorisations nécessaires pour créer des sites dans Sites et des plugins personnels | Application de bureau WorkBuddy, [Node.js](https://nodejs.org/) 24.14 ou version ultérieure et autorisation d’exécuter des scripts locaux |
| Stockage | Base de données d’un site privé rattaché à votre compte | Fichier `.dailens/vault.sqlite` dans votre dossier utilisateur, en clair |
| Guide fourni | `INSTALL.md` | `dailens/README.md` |

Téléchargez uniquement le ZIP de la version choisie. Les deux versions utilisent des bases de données distinctes. Les guides fournis sont principalement en chinois simplifié. Les dates sont déterminées selon l’heure de Pékin (UTC+8).

### Installation dans ChatGPT

Joignez le ZIP à une conversation dans ChatGPT ou Codex avec les autorisations indiquées. Si le ZIP est illisible, décompressez-le et ouvrez le dossier dans Codex. Copiez et envoyez ce message.

```text
Vérifie le contenu du paquet Dailens et suis les instructions du fichier INSTALL.md pour créer un site privé réservé à mon compte et une base de données vide. Ne modifie aucune de mes applications existantes. Vérifie la connexion après l’installation, sans lancer l’initialisation.
```

Vérifiez les droits d’accès au site, puis suivez les indications pour connecter le plugin. Ouvrez une nouvelle conversation et sélectionnez le plugin Dailens que vous venez d’installer. Pour retrouver les mêmes données sur téléphone et sur ordinateur, utilisez le même compte et le même plugin sur les deux appareils.

### Installation dans WorkBuddy

Installez Node.js, puis redémarrez WorkBuddy. Dans « Compétences → Ajouter une compétence → Importer une compétence », sélectionnez le ZIP et activez Dailens. Si l’interface n’accepte que les dossiers, décompressez le ZIP et sélectionnez le dossier `dailens` qui contient directement le fichier `SKILL.md`. Créez une tâche et sélectionnez Dailens.

```text
Vérifie l’installation de Dailens et dis-moi combien d’outils sont disponibles. Ne lance pas encore l’initialisation.
```

Vous devriez voir **35 outils**. Si les scripts ne s’exécutent pas, suivez le guide fourni pour vérifier le connecteur MCP local. Cette version fonctionne sur votre ordinateur. Lorsqu’il est éteint, votre téléphone ne peut pas accéder à la base locale.

### Première utilisation

Demandez d’abord « Ma base de données est-elle déjà initialisée ? Vérifie juste son état. » Si vous avez bien ouvert votre nouvelle base vide, dites « Guide-moi pas à pas pour l’initialiser. » Si vous avez déjà des données, dites « Reprenons là où nous en étions. » Pour faire un essai, écrivez quelques lignes dans votre journal, puis demandez dans une autre conversation « Montre-moi le texte exact de l’entrée que je viens d’enregistrer. »

## Confidentialité et sauvegardes

- La plateforme d’IA choisie traite vos échanges et les données pertinentes renvoyées par les outils. Protégez vos appareils et votre compte.
- Pour transférer une sauvegarde entre téléphone et ordinateur, suivez le guide `SYNC.md` fourni. Exportez manuellement une copie, chiffrez-la et déposez-la dans votre propre **dépôt privé GitHub ou Gitee**. La version 1.2.1 ne propose ni synchronisation bidirectionnelle automatique ni restauration en un clic. Conservez la base d’origine après avoir récupéré le fichier.
- Pour [signaler un problème](https://github.com/MakeABit-AI/Dailens/issues/new), précisez la plateforme, la version, les étapes pour reproduire le problème et le résultat attendu. Les signalements sont publics. N’y joignez ni extraits de journal, ni sauvegardes, ni clés, ni coordonnées personnelles.

## Licence

L’usage personnel non commercial est gratuit. Tout usage commercial nécessite au préalable une licence payante accordée par écrit. Dans votre [demande de licence commerciale](https://github.com/MakeABit-AI/Dailens/issues/new?title=%E5%95%86%E4%B8%9A%E6%8E%88%E6%9D%83%E7%94%B3%E8%AF%B7), précisez brièvement l’usage prévu et le nombre estimé d’utilisateurs. Le tarif et le contrat se discutent en privé. Consultez les conditions complètes dans les fichiers `LICENSE.txt` et `NOTICE.md` du ZIP. Pour recommander Dailens, partagez le [lien du projet](https://github.com/MakeABit-AI/Dailens).
