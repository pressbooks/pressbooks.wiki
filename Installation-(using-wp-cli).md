First, get wp-cli, see:  http://wp-cli.org/ & follow instructions.

Once wp-cli is installed on your server, the following shell commands executed in the site root will download and install a fresh version of Pressbooks. Obviously you need to put in the correct information for your server and install on lines 2 and 3, and enter the correct paths to `WP_PRINCE_COMMAND`, `PB_KINDLEGEN_COMMAND`, `PB_EPUBCHECK_COMMAND` and `PB_XMLLINT_COMMAND` where indicated.

```
wp core download
wp core config --dbname="dbname" --dbuser="dbuser" --dbpass="dbpass"
wp core install --url="http://domain.com" --title="Pressbooks" --admin_user="username" --admin_password="password" --admin_email="user@domain.com" --extra-php <<PHP
/* Pressbooks */
if ( file_exists( ABSPATH . 'wp-content/themes/private-themes.php' ) ) {
	require_once( ABSPATH . 'wp-content/themes/private-themes.php' );
} else {
	\$privatethemes = array();
}
\$GLOBALS['PB_SECRET_SAUCE'] = array( 'BOOK_THEMES' => \$privatethemes );
define( 'WP_DEFAULT_THEME', 'pressbooks-book' );
define( 'PB_PRINCE_COMMAND', '/usr/bin/prince' );
define( 'PB_KINDLEGEN_COMMAND', '/opt/kindlegen/kindlegen' );
define( 'PB_EPUBCHECK_COMMAND', '/usr/bin/java -jar /opt/epubcheck-3.0.1/epubcheck-3.0.1.jar' );
define( 'PB_XMLLINT_COMMAND', '/usr/bin/xmllint' );
PHP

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
```

Note that this does not install the required libraries for export. Instructions to come.