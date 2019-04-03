Voir la terminologie.

Avant la rencontre avec le BDE.
-------------------------------

Préparer les deux clefs USB. Supprimer le contenu sauf la notice prévu pour le déchiffrement.
Vérifier que les collaborateurs de Votix ne sont pas listés et pas d'affinité évidente pour une liste.
Déterminer l'enjeu des élections de cette année, plus il y a d'enjeu, moins on peut se permettre de changer votix cette année.

Rencontre avec le BDE.
----------------------

* Organiser une rencontre avec le BDE (si possible le président)
* Demander si Votix doit être mis en place cette année (Votix n'est mis en place que par demande du BDE)
* Faire un topo sur l'histoire de Votix
* Faire un tour sur les résultats historiques si le BDE est intéressé
* Expliquer que la communication mail pour inviter les gens à voter est gérée par nous
* Valider les horaires prévus de l'ouverture du vote. Proposer d'abord le schéma de l'année dernière, accepter les contraintes horaires du BDE.
* Demander au BDE de fournir ASAP un CSV avec la liste des élèves. Les champs Prénom, Nom, Email, Code groupe ESIEE.
* Demander au BDE de fournir la liste des candidats et s'ils sont éligibles ou pas, valider avec le BDE comment sera affiché
* Valider les cas spéciaux : si l'école cergy doit voter, si il y a des invités hors ESIEE.
* Confier au BDE les clefs Votix et lui expliquer la procédure d'armement, le stockage de la clef privée sur les clefs, qu'il doit impérativement copier/coller ou prendre une capture d'écran du code de vérification du résultat après le déchiffrement.

Installer la plateforme Votix en local
* Installer en local votix
* Lancer les tests unitaires

Installer la plateforme Votix sur AWS
-------------------------------------
* Créer une instance EC2
* Installer nginx/php-fpm et les bon modules php
* Installer le ssl via letsencrypt ou AWS ACM si un load balancer est utilisé
* Envoyer un mail depuis amazon SES pour vérifier que l'email fonctionne toujours, vérifier dans les détails du mail que le SPF et DKIM sont OK
* Vérifier la configuration des heures d'ouverture, que l'heure du serveur est correcte, que la page F.A.Q. et hall-of-fame est à jour.
* Vérifier 2 fois que les templates email sont à jour, les mettre à jour.
* Décider du nom du choix blanc. Le nom du choix blanc doit être suffisament clair.
* Vérifier que l'URL live.php pour les écrans de la rue fonctionne.
* Vérifier toutes les URL, que celles privées ne sont pas sur leurs URL par défaut.

Rencontre avec le SMIG
----------------------

Pour les écrans dans la rue
https://github.com/ClubNix/Votix/wiki/Api-%C3%A9cran-rue

Ouverture du vote
-----------------

* Etre disponible à l'ouverture du vote pour vérifier que le vote s'est bien ouvert automatiquement

Cloture du vote
---------------

* S'assurer que le vote s'est automatiquement cloturé
* Vérifier les logs pour des traces pouvant mettre en doute l'intégrité du vote
* Communiquer au représentant du BDE le mot de passe pour le déchiffrement

Annonce des résultats
---------------------
* Le représentant du BDE déchiffre le vote en autonomie mais être disponible au cas où.
* Etre présent (ou pas) pour noter les résultats annoncés.
* Ne pas répondre aux questions, encore moins des listes. Ne pas leur donner d'espoir ni de faux espoirs.

Post-annonce des résultats
--------------------------

* Récupérer les clefs USB, vérifier que le code de vérification est dedans
* Valider le code de vérification pour s'assurer que le résultat annoncé était correct
* Remercier le SMIG pour l'écran
* Reporter les correctifs dans le github Votix pour l'année prochaine
* Reporter le résultat dans le fichier archive







