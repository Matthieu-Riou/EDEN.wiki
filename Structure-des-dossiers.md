# Architecture 
L'objectif de cette page est d'expliquer la structure hiérarchique des dossiers d'un projet. Pour rappel, EDEN a pour objectif d'aider les chercheurs à structurer leurs expérimentations et à créer des "freeze statement" entre à chacun de leurs run. Pour plus de détail sur la nomenclature, veuillez vous rediriger vers la page dédiée. 

# Architecture du projet
Lorsque vous créez un projet, les dossiers suivants sont créés: 
- data: Dossier où l'on centralise tous les fichiers de données utils aux scripts.
- scripts: Vous y entreposez tous vos scripts ainsi que les scripts de run. 
- notes: Dossier de Notes de suivi de projet.
- runs: Dossier où sont stockés les "freeze statement".

# Architecture d'un run
Lorsque vous lancez un run, les dossiers suivants sont créés: 
- data: c'est un "freeze statement" du dossier data du projet. 
- scripts: c'est un "freeze statement" du dossier scripts du projet.
- notes: c'est un "freeze statement" du dossier notes du projet.  
- results: Dossier où sont stockés les résultats. 

# Question à se poser: 
- Lorsque l'on a un run, on met les fichiers de resultat dans results. (les sorties de scripts en quelque sorte) Les interprétations faites suite à ces fichiers de résultats doivent-elles être mises dans "notes" ou dans "results" ? (je vois mieux dans notes. :) 
