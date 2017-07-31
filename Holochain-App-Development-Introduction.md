# Holochain App Development

> This document provides a jumping off point for getting started developing Holochain applications.  For an overview of the structure and theory of a Holochain application see the [Application Overview](Holochain-Application-Overview).  This document assumes that you have already [installed Holochain](../#installation).

The development life-cycle of a Holochain app:
1. Initialize an dev app directory.
2. Create and run unit tests.
3. Update application DNA to implement what the tests say!
4. rinse and repeat from 3.
5. distribute your app

## 1. Initialize an dev app directory.

The `hcdev` command makes it easy to set up your application directory with the correct structure.  `hcdev init` allows you to initialize an empty app directory or with a clone from an existing app, from a scaffold file produced by our [app development scaffolding system](https://github.com/metacurrency/hc-scaffold).  Please see the [`hcdev` documentation](hcdev-Command) for more details and examples of initializing your application directory using one of these methods.

### Example

``` shell
$ cd /tmp
$ hcdev init myApp
initialized empty application to /tmp/myApp with new UUID:e12f5047-746c-11e7-a451-54ee75d2f20c
$
```

## 2. Create and run unit tests.

Assuming you are following our highly recommended test-driven-development practices, the next step in the dev life-cycle is to write a tests for your application functions.  The `hcdev init` command will have created a general `test` directory, as well as `test` sub-directories for each of the zomes.  Our testing harness provides both stand-alone testing to exercise your application's functions by themselves, as well as integration testing that simultaneously runs test sets in multiple fully functioning holochain nodes.  This allows you to build scenarios with different nodes playing different roles, and then watch the output as these these scenarios unfold.

For details on how to write and run tests please see the [test-driven development documentation](Test-Driven-App-Development) as well as check out tests in the [sample applications](https://github.com/holochain).

### Example

The template app creates a sample test:

``` shell
$ cat /tmp/myApp/dna/sampleZome/test/sample.json
[
    {
        "Convey":"We can create a new sampleEntry",
        "FnName": "sampleEntryCreate",
        "Input": {"content": "this is the entry content",
                  "timestamp":12345},
        "Output": "\"%h1%\"",
        "Exposure":"public"
    }
]
$ hcdev test
Copying chain to: /home/eric/.holochaindev
========================================
Test: 'sample' starting...
========================================
Test 'sample.0' t+0ms: We can create a new sampleEntry

=====================

Test: sample:0
	Expected:	"%!h(MISSING)1%!"(MISSING)
	Got Error:		unknown exposed function: post

	failed! m(
=====================

==================================================================
		+++++ 1 test(s) failed :( +++++
==================================================================
```

This test fails because the code that implements creating a new entry is purposefully commented out in the template.

## 3. Update application DNA.

Writing you application code consists of these parts:

1. global DNA configuration
2. chain entry specification
3. application logic and exposed functions
4. defining validation

### 1. global DNA configuration

There are many aspects of your Holochain application that will need to be configured based on you specific requirements.  See [DNA reference documentation](DNA-Reference) for details.  There are many system level configuration options are under the DHTConfig section.  There may also be application configuration options under the Properties section, especially if you have cloned an application that specifically designed to be customized.  In that case the application designer may have placed many of the customization options in the Properties section.

#### Example
TODO

### 2. chain entry specification

Holochain applications can be thought of as "strongly typed" in that the DNA specifies exactly the types and structure of entries that are committed to the chains.  Chain entry types are declared in the DNA Zomes.  The entry contents can also be tightly specified as JSON with a schema (which the holochain engine will validate), or more loosely specified as a string, in which case all structural data validation will be left the application.

#### Example
TODO

### 3. application logic and exposed functions

TODO

#### Example
TODO

### 4. defining validation

TODO

#### Example

TODO

## Rinse repeat 3.

## Distribute your app

//TODO
