
## What is the ServiceTest?

The `ServiceTest` is a _T object the contains the angular service under test as well as various properties and methods that aid in the unit test of an angular module.

Each of the `ServiceTest` methods are fluent, allow for chaining of methods. The following code sample is located at: [https://github.com/toddbadams/simple-test/tree/master/samples/LoggingService](https://github.com/toddbadams/simple-test/tree/master/samples/LoggingService)

### The Service Under Test
```javascript
(function () {
    'use strict';

    angular.module('s.logging', ['ng'])
        .config(config)
        .constant('loggingDebugEnabled', true)
		.factory('loggingService', loggingService);

    /**
     * Module configuration
     */
    config.$inject = ['$logProvider', 'loggingDebugEnabled'];
    function config($logProvider, loggingDebugEnabled) {
        $logProvider.debugEnabled(loggingDebugEnabled);
    }

    /**
     * The logging service
     */
    loggingService.$inject = ['$log','toaster'];
    function loggingService($log, toaster) {

        function log(method, message, data, source) {
            // log to angular
            $log[method]({
                message: message,
                data: data,
                source: source
            });
            // send message to toaster
            toaster[method](message);
        }

        function logger(source) {
            return {
                debug: function (message, data) {
                    return log('debug', message, data, source);
                },
                error: function (message, data) {
                    return log('error', message, data, source);
                }
            };
        }

        return {
            logger: logger
        }
    }
})();
```

### The Service Specification
```javascript
    var
    message = '854b61fb-5ed1-4bfc-99e5-02e82ed982be',
    data = 'e19b6257-70a9-4ffb-9128-2b948135eb17',
    source = '40f51c9d-a654-4c1a-9a32-2b920068c3b7',
        
    toasterStub = {
        debug: sinon.stub(),
        error: sinon.stub()
    };

_T.createModuleTest('s.logging')
        .describe(function () {
            var loggingModule = this;

            this.createServiceTest('loggingDebugEnabled', 'loggingDebugEnabled Constant')
                .describe(function () {
                    var loggingDebugEnabledTest = this;
                    it('Should be true.', function () {
                        loggingDebugEnabledTest.angularService.should.true;
                    });
                });

            this.createServiceTest('loggingService')
                .injectService({ name: 'toaster', value: toasterStub })
                .describe(function () {
                    var logger,
                        loggingServiceTest = this;

                    beforeEach(function () {
                        logger = loggingServiceTest.angularService.logger(source);
                    });

                    describe('The debug method', function () {
                        beforeEach(function () {
                            logger.debug(message, data);
                        });

                        it('Should call $log.debug with a message.', function () {
                            loggingModule.$log.debug.logs.length.should.be.equal(1);
                            loggingModule.$log.debug.logs[0][0].should.eql({
                                message: message,
                                data: data,
                                source: source
                            });
                        });

                        it('Should call toast.debug with a message.', function () {
                            toasterStub.debug.should.have.been.calledWith(message);
                        });
                    });

                    describe('The error method', function () {
                        beforeEach(function () {
                            logger.error(message, data);
                        });

                        it('Should call $log.error with a message.', function () {
                            loggingModule.$log.error.logs.length.should.be.equal(1);
                            loggingModule.$log.error.logs[0][0].should.eql({
                                message: message,
                                data: data,
                                source: source
                            });
                        });

                        it('Should call toast.error with a message.', function () {
                            toasterStub.error.should.have.been.calledWith(message);
                        });
                    });
                });
        });
```

In this example a `ModuleTest` is created with `_T.createModuleTest(LOGGING_MODULE_NAME)` and then it's `describe` method is called.  This describe method takes a function which is bound to the `ModuleTest` object just created and is assigned to `loggingModule`.

#### Testing The Constant
A `ServiceTest` is created with `this.createServiceTest(LOGGING_DEBUG_ENABLED_CONSTANT, 'loggingDebugEnabled Constant')` and then it's `describe` method is called.  The describe method takes a function which is bound to the `ServiceTest` object just created  and is assigned to `loggingDebugEnabledTest`. Within the `loggingDebugEnabledTest` object the `angularService` property is accessed and tested with `loggingDebugEnabledTest.angularService.should.true;`.


## When to use a ServiceTest?

Use a `ServiceTest`:

1. When testing an angular service, factory, value, constant, or filter.


## Constructor

#### `Module.createServiceTest(name, title [optional])`

#### `name`
The name of the angular service.

#### `title` [optional]
A title to display when running tests under this service. It is defaulted to (name + ' Service').



## Read-Only Properties

#### `angular Service` 
An angular Service can create a service of any type, whether it be a primitive, object literal, function, or even an instance of a custom type.


#### `moduleTest` 
The parent `_T` module test object.

#### `name` 
The name of the angular service.

#### `title` 
A title to display when running tests under this service. 




## Methods

#### `createMethodTest(name, args)` 
Creates the `MethodTest` object.  name is function name on the service.  args is an array of arguments to pass to the method.

#### `describe(testFn, title [optional])` 
Instantiates a mocha `describe` block with the optional display title. 

A mocha `beforeEach` is instantiated which creates the angular module as a mock using angular mocks, which is then added as a property of the `Module`  as `angularModule`.  Additionally the following angular specific objects/functions are added as properties on the `Module`, which facilitate testing within the `testFn` function.

After the `testFn` function completes a module level tear down function is run, based upon settings (see `dumpLogsOnTeardown()`). 

The `testFn` is run immediately, so settings such as `dumpLogsOnTeardown` should be defined prior to the `describe` method.

#### `inject([service1, service2, ...])` TBD
Creates a number of empty angular modules with the names provided, such as mod1, mod2, etc.  If the module under test has a dependency on second module, the second module is listed in the inject array.  This replaces it (if it exists) with an empty module, thus    allowing the services, directives, controllers, filters, and configuration information to be stubbed or mocked.  For example a module defined in code as:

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