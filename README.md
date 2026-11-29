# movietowear-redirections

Redirections 301 des domaines secondaires de MOVIETOWEAR vers le site principal :

| Domaine (avec et sans www) | Cible |
| --- | --- |
| movietowear.es | https://www.movietowear.com/es |
| movietowear.de, movietowear.it, movietowear.eu, movietowear.co.uk | https://www.movietowear.com/en |

Ce dépôt est déployé par Git sur l'hébergement OVH gratuit de movietowear.co.uk, qui fournit le certificat SSL Let's Encrypt.
Les redirections du Manager OVH ne fonctionnent pas en HTTPS, d'où cette solution.

Pour modifier une cible : éditer `.htaccess`, puis lancer « Déployer » dans OVH (Hébergements > movietowear.co.uk > Mes sites > Git).
