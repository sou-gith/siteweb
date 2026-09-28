# SiteWeb
Déploiement d'un premier site.


sorya.local - mon CV

J'ai configuré un virtual host Apache pour servir mon CV en local sous sorya.local.


1. Installation de git

sudo apt update
sudo apt install git
git --version


2. Config Apache

Création du fichier :
sudo nano /etc/apache2/sites-available/sorya.local.conf

Contenu :

<VirtualHost *:80>
    ServerName sorya.local
    DocumentRoot /var/www/html/sorya

    <Directory /var/www/html/sorya>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/sorya.local-error.log
    CustomLog ${APACHE_LOG_DIR}/sorya.local-access.log combined
</VirtualHost>


3. Activation

sudo a2ensite sorya.local.conf
sudo a2dissite 000-default.conf
sudo apache2ctl configtest
sudo systemctl reload apache2


4. CV

Le fichier index.html (mon CV) est dans :
/var/www/html/sorya/


5. hosts

Ajouté dans /etc/hosts :
127.0.0.1   sorya.local


6. Vérifs faites

sudo systemctl status apache2
ls -l /etc/apache2/sites-available/sorya.local.conf
ls -l /etc/apache2/sites-enabled/
ls -l /var/www/html/sorya/
sudo apache2ctl configtest


Accès :
http://sorya.local


Pour que les autres puissent y accéder :
sorya.local marche que en local.
Faut le mettre en ligne (GitHub Pages) ou utiliser ngrok.
Sur le même wifi on peut ajouter l'IP du serveur dans le hosts des autres machines.


Commandes utiles :

sudo systemctl reload apache2
ls -l /etc/apache2/sites-enabled/
sudo apache2ctl configtest

