# Astro Player — IPTV XUI One, panel d'activation et application Android / iOS

**La solution IPTV complète, prête à votre nom.** Développée par **AwiiDev**, elle réunit deux pièces :

- **Un panel d'activation relié à XUI One.** Vous y créez les codes d'activation de vos clients et vous les gérez.
- **Une application complète en Flutter pour Android, iOS et Android TV.** Le client saisit son code d'activation :
  l'application se connecte à votre serveur, sans identifiants ni lien M3U à taper.

![Astro Player, l'écran Direct](screenshots/01-direct.webp)

> Ce dépôt présente le projet en images. Le code source n'est pas publié.

## L'activation par code

1. Vous créez un code d'activation dans le panel, pour un client.
2. Le client installe l'application et saisit ce code.
3. L'application s'active et charge les chaînes, les films et les séries de votre serveur XUI One.

Vous gardez la main depuis le panel : un code se crée, se suit et se désactive sans toucher à l'application.

## Ce que fait l'application

- **TV en direct** : catégories, liste des chaînes, lecteur intégré et zapping rapide.
- **Films et séries** : affiches, catégories, fiches détaillées et reprise de la lecture.
- **Guide des programmes (EPG)** : grille XMLTV, avec ce qui passe maintenant et ensuite.
- **Agenda sportif** : les rencontres du jour, avec rappels.
- **Recherche** dans les chaînes, les films et les séries.
- **Trois langues** : français, arabe (interface de droite à gauche complète) et anglais.
- **Réglages** : lecture automatique, fond animé, rappels et mises à jour.
- **Android, iOS et Android TV**, avec une navigation pensée pour la télécommande.

## Captures

| Lecteur vidéo | Films |
|---|---|
| ![Lecteur](screenshots/02-player.webp) | ![Films](screenshots/03-films.webp) |

| Catalogue | Agenda sportif |
|---|---|
| ![Catalogue](screenshots/04-affiches.webp) | ![Agenda sportif](screenshots/05-sport.webp) |

| Guide des programmes | Séries |
|---|---|
| ![Guide des programmes](screenshots/06-guide.webp) | ![Séries](screenshots/07-series.webp) |

| Langues | Réglages |
|---|---|
| ![Choix de la langue](screenshots/08-langue.webp) | ![Réglages](screenshots/09-reglages.webp) |

Astro Player ne fournit aucune chaîne ni aucun contenu : l'application se connecte au serveur XUI One de l'opérateur.

## Technologies

Application : Flutter · Dart · Cubit / BLoC · moteur de lecture mpv · Xtream Codes · M3U · XMLTV

Serveur : XUI One, avec le panel d'activation par code

## Démo, prix et version à votre nom

Le panel et l'application sont disponibles sur devis, avec une démo. Contactez **AwiiDev** :

- Site : [awiidev.site](https://awiidev.site)
- WhatsApp : [+213 660 90 51 35](https://wa.me/213660905135?text=Bonjour%20AwiiDev%2C%20je%20suis%20int%C3%A9ress%C3%A9%20par%20Astro%20Player.)
- Facebook : [facebook.com/awiidev](https://facebook.com/awiidev)
- GitHub : [github.com/AwiiDev](https://github.com/AwiiDev)

© AwiiDev. Tous droits réservés.
