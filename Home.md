Welcome to the tffdevops wiki!

TODO:
Pour lundi soir :
- Améliorer les outils de communication (todo, listing de doc intéressante, etc)
- Se renseigner tous sur les technologies employées (Cloud hybrid, kubernetes, Azure, Python, API REST)


Etapes: 
1. Utiliser github et les différents outils
2. Créer cluster kubernetes sur cloud privé (raspi) et cloud public (azure) et assurer la redondance du cloud privé (backup des fichiers conf sur github pour remplacer facilement un raspi défectueux, redondance des appli de routage?)
3. Faire communiquer les deux clusters (éventuellement via l'application ?)
4. Définir un projet pour l'application (appli web en python avec db sqlite ? Calculatrice avec historique des opérations seulement sur le cloud privé ?)
5. Permette a l'application de tourner sans le cloud privé (en se passant des données historique, mais sans que ça plante et en augmentant le nombre de pods sur azure) ou sans le cloud public (réduire la complexité des opération possible sur la calculatrice pour pas "saturer le système"?)

1. Créer appli basique et intégrer outils devops
2. Failover avec raspi
2. Cloud hybride