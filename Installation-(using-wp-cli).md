1. get wp-cli, see:  http://wp-cli.org/ & follow instructions.

2. Assuming  wp-cli is installed on your server, the following shell commands executed in the site root will download and install a fresh version of Pressbooks. Obviously you need to put in the correct information for your server and install on lines 2 and 3.

``
    wp core download
    wp core config --dbname="dbname" --dbuser="dbuser" --dbpass="dbpass"
    wp core install --url="http://domain.com" --title="Pressbooks" --admin_user="username" --admin_password="password" --admin_email="user@domain.com"
    wp core multisite-convert --title="Pressbooks"
    wp plugin delete hello
    wp plugin update-all
    wp plugin install pressbooks
    wp plugin activate --network pressbooks
    wp theme list
    wp theme enable pressbooks-book --network
    wp theme enable clarke --network
    wp theme enable donham --network
    wp theme enable fitzgerald --network
    wp theme enable austen --network

``

Note that this does not install the required libraries for export. Instructions to come.