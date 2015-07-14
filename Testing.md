## Unit Testing

We are using [mocha](http://visionmedia.github.com/mocha/) for unit testing. We
are using the BDD mode of mocha. We complement it with [chaijs](http://chaijs.com/) 
for expectations (e.g. `expect(variable).to.equal("pepe")`).

Test cases are stored in `test/spec` and should follow the same directory
structure as the matching javascript files.

The test suite is defined in `test/index.html`.

### Running tests

Run tests in command-line using `grunt test` or run them in a web page using
`grunt server:test`. The latter method allows for easily viewing the results,
choosing one particular test to repeat etc.

### Example test case using mocha:

```js
'use strict';
describe('models/auth tests', function () {
  var AuthModel;

  before(function (done) {
    require([
      'models/auth'
    ], function (model) {
      AuthModel = model;
      done();
    });
  });

  it('should initialize with empty parameters', function () {
    var auth = new AuthModel();
    expect(auth.get('loggedIn')).to.equal(null);
    expect(auth.get('userId')).to.equal(null);
    expect(auth.get('password')).to.equal(null);
  });
});
```
### Example stub usage:

```js
var credStub = sinon.stub(authStorage, 'load');
credStub.returns({userId: 'chuck', password: 'pass'});
//
// now, any call to authStorage.load will use the stub
// ...
//
credStub.restore(); // restore normal authStorage function
```

### Example mock usage:

```js
// we use prototype because we want to intercept all instances
var mock = sinon.mock(AuthModel.prototype);
mock.expects('_navigate').withArgs('index').once();

var auth = new AuthModel();
auth.set({ loggedIn: true });

// Always call verify() to run expectations
mock.verify();
```

### Example mocking the clock to travel to the future:

```js
// Initialize the clock stub
var clock = sinon.useFakeTimers();

this.view.render();

// Travel 16 seconds to the future
clock.tick(16000);

// Do the expectations
expect(this.view.$el.find('h3')).to.have.length(0);

// Always restore the clock!
clock.restore();
```


### When to use what

Mocks documentation is in [Sinonjs site](http://sinonjs.org/docs).

* Use `expect` to verify that return values comply with what is required 
* Use [stubs](http://sinonjs.org/docs/#stubs) when you want to return static objects 
  or values for some calls.
* Use [mocks](http://sinonjs.org/docs/#mocks) when you want to test the behaviour of a method.

### Notes about testing

Use of globals is disallowed in tests by default. This is enforced by mocha and
will be triggered during testing. Configuration for allowed globals is in
`test/index.html`.


## Testing with simulator

We are working with a target of v1_0_1 for the Gaia user interface (the interface that you see 
on the device).
The standalone simulator allows you to choose a specific version so it's ideal for us.
* They are all in [Mozilla B2G nightly repository](http://ftp.mozilla.org/pub/mozilla.org/b2g/nightly/)

### Install the simulator

We will be using the latest `b2g18_v1_0_1` (Gecko v18, Gaia version 1.0.1), get 
[it from mozilla](http://ftp.mozilla.org/pub/mozilla.org/b2g/nightly/latest-mozilla-b2g18_v1_0_1/)

* Download and install the package for your system

### Install gaia

Clone the repository
```sh
  git clone https://github.com/mozilla-b2g/gaia.git
```

### Create local configuration file

Make sure to have a `grunt.local.json` file that has the correct paths for your B2G 
installation and your gaia installation.

There is a sample file that you should copy. Your local file is not to be uploaded to the git repo.

### Launch the simulator

Launch the simulator using:
```sh
  grunt simulate
```

If you want to have some pre-generated contacts, copy `contacts.json.sample` to `contacts.json` before executing:
```sh
  grunt simulate
```

To remove the generated contacts:
```sh
  grunt clean-contacts
```


Internally, the 'simulator' task will do:

* Create a soft link from the GAIA apps home to the DIST directory of the application. 
  This means you don't have to copy any files there.
* Build the application and copy all files to DIST directory
* Kill the simulator if it's already running
* Launch the simulator with the correct profile


## Testing with the device

Assuming you have installed Gaia, as described above. You can use the following tasks:

### Install only your application

```sh
  grunt push
```

### Clean all applications and install again (make-gaia)

```sh
  grunt push-clean
```

### Reset the device properties and applications and install

```sh
  grunt push-hard
```


# Design

## CSS/Stylesheets - SASS

We are using sass syntax (the indented one) instead of scss for clarity.

Files are stored in `app/styles`.

We are using compass for its mixins and sprite compilation.

compass (which calls sass) is automatically invoked when running grunt tasks.



## Optional tools

### nvm node version manager

If you need to have multiple versions of node, [nvm](https://github.com/creationix/nvm) 
helps manage them. There are some known incompatibilities between phantomjs and node 0.10.0 
at the time of this writing (2013.03.19).

To make sure everything works, install the 0.10.1 version (you can also use the older 0.8.x versions).

```sh
curl https://raw.github.com/creationix/nvm/master/install.sh | sh
```

Set 0.10.1 as the default node:

```sh
nvm ls
nvm install 0.10.1
nvm use 0.10.1
nvm alias default 0.10.1
          (to set default version)
```