# eden.sh
Il est un dispatcher. L'utilisateur se sert de ce script pour tous les fonctionnalités de base. Pour des soucis de facilité d'organisation et de travail d'équipe, il ne sert que de dispatcher et appelle d'autres scripts pour effectuer les tâches demandées pour l'utilisateur.   

# install.sh
Permet d'installer le projet

# init.sh
Initialise un projet. Il crée un fichier de configuration (json ou variable d'ENV ?) et les dossiers structurant le projet. 

# run.sh
Permet d'exécuter une commande du dossier script. Un *freeze statement* du projet est sauvegardé dans le dossier *runs*. 

# Questions 
- Pour le script *install.sh* est-ce qu'il doit servir à créer des liens, ou vraiment à copier tous les fichiers scripts d'eden ? Le problème de seulement faire des liens et que si l'on supprime le repo, tout est cassé. L'avantage est que la mise à jour se faire par une simple commande *git pull*. 

