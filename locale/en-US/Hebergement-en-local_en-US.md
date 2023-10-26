Il y a une possibilité d'héberger votre serveur API et votre base de données chez vous. Pour cela, vous pouvez suivre les étapes qui suivent.

## Matériel nécessaire

- un ordinateur toujours allumé (Windows 10 minimum, Linux ou Mac)
- Docker : [Procédure d'installation](https://docs.docker.com/engine/install/)
- Accès internet

## Étapes

1. Créer un répertoire dans votre ordinateur.
1. Télécharger le fichier docker-compose.yaml disponible [ici](https://github.com/DFC-Informatique-Cegep-de-Sainte-Foy/420-W57-SF_E23_4394_TrackSense_ServeurWeb/blob/main/docker-compose.yaml) et le mettre dans le dossier.
    > ![docker-compose](./Documentation/images/Download_docker-compose.PNG)
1. Télécharger le script sql disponible [ici](https://github.com/DFC-Informatique-Cegep-de-Sainte-Foy/420-W57-SF_E23_4394_TrackSense_BD/blob/main/src/script_MySQL.sql) et le mettre dans le dossier.
    > ![script sql](./Documentation/images/Download_script_sql.PNG)
1. Vérifier que Docker est en cours d'exécution.
1. Ouvrir un terminal dans le répertoire créé.
1. Exécuter la commande suivante : `docker-compose up -d`.
    1. Docker va télécharger les images nécessaires
        > ![docker-compose](./Documentation/images/Docker-compose_up_1.PNG)
    1. Docker va ensuite créer les containers : votre application Web et votre base de données
        > ![docker-compose](./Documentation/images/Docker-compose_up_2.PNG)
1. Vérifer que tout fonctionne avec la commande `docker-compose ps`. Le statut devrait indiquer `Up`.
    > ![script sql](./Documentation/images/Docker-compose_ps.PNG)
1. Lancer votre navigateur et entrer l'url suivante : `localhost/swagger`.
    > ![script sql](./Documentation/images/Browser_swagger.PNG)
1. Vos serveurs fonctionnent !
1. Vous pouvez maintenant récupérer l'adresse ip de votre ordinateur. Utilisez la commande `ipconfig` dans un terminal si vous êtes sur Windows. Sur Linux, vous pouvez utiliser la commande `ifconfig`. Lorsque vous aurez installé l'application mobile, vous pourrez 
la mettre à jour avec votre adresse ip (procédure [ici](https://github.com/DFC-Informatique-Cegep-de-Sainte-Foy/420-W57-SF_E23_4394_TrackSense_AppMobile/wiki/Manuel-d'utilisation_en-US#modifier-le-lien-de-lapi)).
1. !! ATTENTION !! Votre serveur n'est accessible que depuis le réseau où se trouve votre ordinateur. Pour le rendre accessible depuis l'extérieur, vous pouvez utiliser un service tel que [ZeroTier](https://www.zerotier.com/download/).
1. Vous pouvez passer à la suite [ici](https://github.com/DFC-Informatique-Cegep-de-Sainte-Foy/TrackSense/wiki#4-application-mobile_en-US).

## Dépannage

- Si vous devez relancer vos serveurs, retourner dans le répertoire où se situe vos fichiers `docker-compose.yaml` et `script_MySQL.sql`, ouvrir un terminal et exécuter la commande `docker-compose up -d`.