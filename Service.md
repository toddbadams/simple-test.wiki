
## What is the Factory?

The `Factory` is a _T object the contains the angular service under test as well as various properties and methods that aid in the unit test of an angular module.

Each of the `Factory` methods are fluent, allow for chaining of methods, as shown.

```javascript
_T.createModule('app.people.person')
        .describe(function () {
            this.createFactory('personDataService')
                .describe(function () {
					...
                });
        });
```

In this example a `Module` is created with `_T.createModule('someAngularModule')` and then it's `describe` method is called.  The describe method takes a function which is bound to the `Module` object just created.

The `Factory` is created with `this.createFactory('personDataService')` and then it's `describe` method is called.  The describe method takes a function which is bound to the `Factory` object just created. 


## When to use a Factory?

Use a `Factory`:

1. When testing an angular factory.



## Constructor


#### `Module.createFactory(name, title [optional])`

#### `name`
The name of the angular factory.

#### `title` [optional]
A title to display when running tests under this factory. It is defaulted to (name + ' Factory').


## Read-Only Properties

#### `angularFactory` 
An angular Factory can create a service of any type, whether it be a primitive, object literal, function, or even an instance of a custom type.

#### `methods` 
A hashed object of methods within the factory, specified with .

#### `module` 
The parent module object.

#### `name` 
The name of the angular module.

#### `title` 
A title to display when running tests under this factory. It is defaulted to (name + ' Factory').




## Methods

#### `createMethod(name, args)` 
Creates the `Method` object.  name is function name on the factory.  args is an array of arguments to pass to the method.

```javascript
	_T.createModule('app.people.person')
	        .describe(function () {
	            this.createFactory('personDataService')
	                .describe(function () {
	                    this.createMethod('get', [personId])
	                        .it('get the person data', function () { ... });
	                });
	        });
```

#### `describe(testFn, title [optional])` 
Instantiates a mocha `describe` block with the optional display title. 

A mocha `beforeEach` is instantiated which creates the angular module as a mock using angular mocks, which is then added as a property of the `Module`  as `angularModule`.  Additionally the following angular specific objects/functions are added as properties on the `Module`, which facilitate testing within the `testFn` function.

After the `testFn` function completes a module level tear down function is run, based upon settings (see `dumpLogsOnTeardown()`). 

The `testFn` is run immediately, so settings such as `dumpLogsOnTeardown` should be defined prior to the `describe` method.

#### `inject([mod1, mod2, ...])` 
Creates a number of empty angular modules with the names provided, such as mod1, mod2, etc.  If the module under test has a dependency on second module, the second module is listed in the inject array.  This replaces it (if it exists) with an empty module, thus allowing the services, directives, controllers, filters, and configuration information to be stubbed or mocked.  For example a module defined in code as:

```javascript
	angular.module('someAngularModule', ['secondModule']);
```

defines an angular module with the name 'someAngularModule', which has a dependency on another module 'secondModule'.  The test module should then be defined as:

```javascript
	_T.createModule('someAngularModule')
		.inject('secondModule')
		.describe(function(){
			// test some stuff...
		});
```