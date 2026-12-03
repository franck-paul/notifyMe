# Plugin notifyMe pour Dotclear 2

[![Release](https://img.shields.io/github/v/release/franck-paul/notifyMe)](https://github.com/franck-paul/notifyMe/releases)
[![Date](https://img.shields.io/github/release-date/franck-paul/notifyMe)](https://github.com/franck-paul/notifyMe/releases)
[![Issues](https://img.shields.io/github/issues/franck-paul/notifyMe)](https://github.com/franck-paul/notifyMe/issues)
[![License](https://img.shields.io/github/license/franck-paul/notifyMe)](https://github.com/franck-paul/notifyMe/blob/main/LICENSE)

## Présentation

Affiche dans le navigateur des notifications d’administration lorsqu’un nouveau commentaire ou rétrolien arrive, ou lorsqu’un billet ouvert est modifié ailleurs.

![Exemple de notification](http://open-time.net/public/screenshots/2015/notify-me-display.jpg)

Ce plugin affiche des notifications dans les pages d’administration lorsqu’un nouveau commentaire ou rétrolien est publié sur le blog sélectionné, ou lorsque le billet ou la page en cours d’édition est modifié ailleurs (autre navigateur, ordinateur, utilisateur, …).

![Réglages du plugin](http://open-time.net/public/screenshots/2015/notify-me-prefs.jpg)

Par défaut, les nouveaux commentaires sont vérifiés toutes les 30 secondes et les modifications des billets toutes les 60 secondes. Les commentaires et rétroliens indésirables ne déclenchent pas de notification, pas plus que vos propres commentaires et rétroliens. Ces intervalles se règlent dans « Mes préférences », onglet « Mes options ».

Chaque type de notification peut être activé ou désactivé, indépendamment de l’activation du plugin.

## API

Comment afficher une notification du navigateur avec ce plugin.

### En JavaScript

## Méthode historique

Chargez `/js/notify.js` si nécessaire, puis appelez `notifyBrowser(msg[,title])` :

```html
<script src="index.php?pf=NotifyMe/js/notify.js"></script>
<script>
    notifyBrowser('Hello world!');
</script>
```

## Utiliser le module

```html
<script>
    import { notifyBrowser } from './index.php?pf=notifyMe/js/notify.mjs';
    notifyBrowser('Hello world!');
</script>
```

Ou :

```html
<script>
    const notifyMe = import('./index.php?pf=notifyMe/js/notify.mjs');
    notifyMe.notifyBrowser('Hello world!');
</script>
```

### En PHP

```php
#!php
use Dotclear\Plugin\notifyMe\Helper as NotifyMe;
NotifyMe::NotifyBrowser(msg[,title]);
```

## Licence

GPL v2 : vous pouvez librement créer un fork et redistribuer ce plugin. Si vous le trouvez utile, vous pouvez aussi m’offrir une 🍺 ou même une 🍻 !

## Problèmes connus

- ⚡ Le plugin autosave déclenche une notification à chaque enregistrement.
