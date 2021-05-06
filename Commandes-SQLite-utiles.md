```
# Installer sqlite3
sudo apt-get install sqlite3

# /!\ Utiliser sudo pour prendre les droits sinon possible d'erreur à l'ecriture
sudo -u votix [...]

# Vérifier les candidats
echo 'select * from candidates;'|sqlite3 var/votix.sqlite

# Vérifier toute la base
sqlite3 var/votix.sqlite .dump

# Annuler un vote durant les tests
sqlite3 var/votix.sqlite 'update voters set ballot=null,signature=null where email="plop"'

# Ajouter un utlisateur à chaud
echo 'INSERT INTO voters (login, firstname, lastname, email, promotion) VALUES("email", "prenom", "nom", "email", "XX_promo")'|sqlite3 var/votix.sqlite

# Vider tous les votes
# sqlite3 var/votix.sqlite 'update voters set ballot=null,signature=null'
```