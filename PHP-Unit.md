# PHP Unit

The Pressbooks unit testing framework was built (then slightly tweaked) using [WP-CLI](https://github.com/wp-cli/wp-cli/wiki/Plugin-Unit-Tests). The tests run automatically on commit via [Travis-CI](https://travis-ci.org/pressbooks/pressbooks) with more in-depth reporting via [Coveralls.io](https://coveralls.io/github/pressbooks/pressbooks?branch=dev)

To run execute the tests locally, do:

```bash
cd /path/to/wordpress/wp-content/plugins/pressbook
bash bin/install-wp-tests.sh wordpress_test DBUSER DBPASS localhost latest
phpunit
```

* Replace `/path/to` with your path. 
* `wordpress_test` is the name of a new test database (**all data will be deleted!**)
* `DBUSER` is your MySQL user name
* `DBPASS` is your MySQL user password
* `localhost` is your MySQL host
* `latest` is the WordPress version; could also be `3.7`, `3.6.2` etc.
* [PHPUnit is installed...](https://phpunit.de/manual/4.8/en/installation.html).

The bash script installs a copy of WordPress and the WordPress unit testing tools in`/tmp`. It then creates a new tests database to be used while running tests. The bash script can be run multiple times without errors, but it will *not* overwrite previously existing files.

Tests are in `/tests/*.*` 

Tests cover the code in `/includes/*.*`

Please [help us improve code coverage!](https://coveralls.io/github/pressbooks/pressbooks?branch=dev) 

## More info:

 + [PHPUnit Assertions](https://phpunit.de/manual/4.8/en/appendixes.assertions.html)
 + [WP_UnitTestCase + Object Factories](http://codesymphony.co/writing-wordpress-plugin-unit-tests/#object-factories)
 + [How to Write Testable Code](http://code.tutsplus.com/tutorials/how-to-write-testable-and-maintainable-code-in-php--net-31726)