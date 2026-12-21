# social-stats

`stats.json` : relevé public des statistiques des comptes sociaux de Ludo
(CyberK et Dota Turbo Leaderboard : abonnés, vues, likes, commentaires par
publication). Ce sont des chiffres déjà publics sur les plateformes.

Le fichier est régénéré chaque soir (vers 20 h 56, heure de Paris) par la
collecte quotidienne des statistiques, puis republié ici. L'application
Android « Dashboard réseaux sociaux » (dépôt privé `social-dashboard`) le
télécharge au lancement depuis l'URL brute de ce dépôt public :

https://raw.githubusercontent.com/Ludovick127/TrafficSimulation/main/social-stats/stats.json

Ne pas éditer `stats.json` à la main : il est écrasé à chaque collecte.
