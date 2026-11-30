# AutoModerator de r/TechnologieFrance

Configuration [AutoModerator](https://support.reddithelp.com/hc/en-us/articles/15484574206484-Automoderator) utilisée sur [r/TechnologieFrance](https://www.reddit.com/r/TechnologieFrance/), une communauté d'entraide sur la technologie.

## Ce qu'elle fait

- **Met en file de modération** les contenus à vérifier : comptes jugés à risque par Reddit, posts de comptes de moins de 3 jours, liens postés par des membres sans historique sur le sub, promo et affiliation, piratage, arnaques, numéros de téléphone et adresses e-mail.
- **Retire les liens raccourcis** (bit.ly, tinyurl…) et explique à l'auteur comment reposter.
- **Signale aux modérateurs** les textes qui ressemblent à du texte généré par IA, sans jamais les retirer.
- **Pose un flair de thème** sur les posts publiés sans flair : Cybersécurité, IA & Automatisation, Emploi & Carrière, Smartphone, Informatique, Multimédia ou Question.
- **Ajoute un rappel épinglé** selon le flair : conseils pour les questions, où signaler une arnaque, transparence pour les tests et avis.
- **Répond à des commandes** en commentaire :
  - `!resolu` : l'auteur du post le marque comme résolu ;
  - `!wiki`, `!securite`, `!depannage`, `!materiel`, `!regles` : liens vers les pages utiles.
- **Donne un échelon de membre** selon le karma gagné sur le sub, de Bit à Yotta-octet.

## Installation

1. Dans les outils de modération, créez les flairs de post utilisés, avec exactement ce texte : Résolu, Question, Cybersécurité, IA & Automatisation, Emploi & Carrière, Smartphone, Informatique, Multimédia.
2. Ouvrez `https://old.reddit.com/r/<votre sub>/wiki/config/automoderator`, cliquez sur **edit**, collez le contenu de `automoderator.yaml` et enregistrez.
3. Pour un autre sub, remplacez `TechnologieFrance` et les liens du wiki par les vôtres.
4. Testez avec un compte qui n'est pas modérateur : les modérateurs sont exemptés par défaut des règles de modération.

## Limite sur les communautés récentes

Sur les subreddits créés récemment ou qui n'ont jamais utilisé AutoModerator, Reddit refuse les actions `filter`, `remove`, `report` et `approve` ([aide Reddit](https://support.reddithelp.com/hc/en-us/articles/15484574206484-Automoderator)). Les flairs, rappels, commandes et échelons y fonctionnent ; les règles de modération doivent être retirées ou remplacées par des alertes modmail.
