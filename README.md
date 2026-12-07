# Seconde Main — CTF routeur

CTF en mode histoire, jouable dans le navigateur. Tu achètes un vieux routeur **Kerlynx KX-300N** dans un vide-grenier et tu le démontes chapitre par chapitre pour découvrir ce que son ancien propriétaire y a laissé.
site est en ligne sur https://vbenji23.github.io/seconde-main-ctf/
## Les 6 chapitres

1. **L'annonce** : métadonnées de photo
2. **Le boîtier** : identifier un port série de debug au multimètre
3. **La console série** : vitesse de liaison et chargeur de démarrage
4. **Le firmware** : signatures binaires et extraction du système de fichiers
5. **L'interface web** : secrets mal stockés et diagnostic réseau mal filtré
6. **L'ancien propriétaire** : données personnelles restées dans la config, et bonnes pratiques

Les drapeaux sont au format `KX{...}`. Ils sont vérifiés par empreinte SHA-256, et chaque contenu est chiffré avec la réponse du chapitre précédent : lire le code source ne donne pas les solutions.

## Jouer

Ouvre `index.html` dans un navigateur, ou active GitHub Pages sur le dépôt.

## Avertissement

Kerlynx, le KX-300N, les personnes et les données sont **fictifs**. Tout est simulé dans la page, aucun vrai appareil n'est visé. Projet pédagogique réalisé dans le cadre de ma formation en cybersécurité à Guardia Cyber School.
