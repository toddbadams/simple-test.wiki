
## What is the Module?

The `Module` is a _T object the contains the angular module under test as well as various properties and methods that aid in the unit test of an angular module.

Each of the `Module` methods are fluent, returning the module itself, thus allow for chaining of methods, as shown.

```javascript
	var myModule;
	_T.createModule('someAngularModule')
		.describe(function(){
			myModule = this;
		});
```

In this example a `Module` is created with `_T.createModule('someAngularModule')` and then it's `describe` method is called.  The describe method takes a function which is bound to the `Module` object just created.


## When to use a Module?

Use a `Module`:

1. At the start of every set of unit tests.



## Constructor


#### `_T.createModule(name, title [optional])`

#### `name`

The name of the angular module.

#### `title` [optional]

A title to display when running tests under this module. It is defaulted to (name + ' module').


## Properties

#### `name`

The name of the angular module.

#### `title` [optional]

A title to display when running tests under this module. It is defaulted to (name + ' module').

#### `controllers` [read only]

A hashed object of controllers under test within the module.

#### `directives` [read only]

A hashed object of controllers under test within the module.

#### `services` [read only]

A hashed object of controllers under test within the module.



## Methods


#### `addControllers(name, title [optional])` 

Creates the `Controller` object.  name is the angular controller name, and title is an optional display title.

#### `addDirective(name, title [optional])` [read only]

Creates the `Directive` object.  name is the angular controller name, and title is an optional display title.

#### `addServices(name, title [optional])` [read only]

Creates the `Service` object.  name is the angular controller name, and title is an optional display title.


#### `describe(testFn, title [optional])` [read only]

Instantiates a mocha `describe` block with the optional display title. 


A mocha `beforeEach` is instantiated which creates the angular module as a mock using angular mocks, which is then added as a property of the `Module`  as `angularModule`.  Additionally the following angular specific objects/functions are added as properties on the `Module`, which facilitate testing within the `testFn` function.

* $injector
* $compile
* $controller
* $rootScope
* $httpBackend
* $q
* $log


After the `testFn` function completes a module level tear down function is run, based upon settings (see `dumpLogsOnTeardown()`). 

The `testFn` is run immediately, so settings such as `dumpLogsOnTeardown` should be defined prior to the `describe` method.

#### `dumpLogsOnTeardown()` 

If added the contents of each of the `$log` logs will be written to the console during the module teardown.