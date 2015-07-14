## How to run

Run a webserver which watches for file changes and auto compiles SASS/CoffeScript
code:

```sh
$ grunt server
```

You can leave the console open while you work and it will keep compiling the
assets, and reloading the page automatically.

You can open this in Firefox Nightly to debug:
[http://localhost:9000](http://localhost:9000).

## How to run unit tests and jshint (syntax checking [aka lint])

Execute all the JSHint checks:

```sh
$ grunt jshint
```

Execute all the tests from the command line via PhantomJS:

```sh
$ grunt test
```

Or just run a webserver to be able execute the tests from any browser:

```sh
$ grunt server:test
```

The server will be listening at [http://localhost:9002](http://localhost:9002)

#### Important note

Before committing code, be sure that the code passes the JSHint checks and all
the tests. You can run `grunt` with no arguments to check that everything is
ok.

To install a git hook that automatically runs `grunt` before every commit,
create a file called `.git/hooks/pre-commit` with the following content:

```sh
#!/bin/sh

grunt jshint > /dev/null 2>&1
[ $? -ne 0 ] && echo "There are JSHint errors... aborting commit" && exit 1

grunt test > /dev/null 2>&1
[ $? -ne 0 ] && echo "The tests are failing... aborting commit" && exit 1

exit 0
```

**Note:** Don't forget to give execution permissions to this file!

## How to deploy

Run a server with the deployable version of the app:

```sh
$ grunt server:dist
```

This will have all the minimized JS and CSS code into single files.

To create the distributable code, just run:

```sh
$ grunt
```

This will create all the HTML, CSS, JS and assets into the `dist/` folder.



# Code Structure

## MVC-like system

We are using Backbone as the MVC-like system, sometimes referred to as MVV when
it's in the client side since there are not really controllers.

## Templating system

Due to the limitations of the OWD we are using Handlebars instead of the more
commonly used Underscore system. Handlebars has the advantage of pre-compiling
the templates.

Templates use extension `.hbs`. Documentation can be found in
[Handlebars](http://handlebarsjs.com/expressions.html) and
[mustache](http://mustache.github.com/) sites.

Javascript can't be used in templates, although Helpers can be used when extra
functionality is needed.

During development, templates are compiled by grunt into `.tmp/scripts/templates.js`. This is very useful for debugging.