# Rationale

This page details design decisions and rationale including tradeoffs.

## deps.edn vs lein vs boot

- deps.edn was selected for simplicity of setup.
- If a developer has Clojure downloaded they have access to deps.edn and can start the application and run the tests.

## Configuration

There are two configuration inputs:

### Command line

- This uses the clojure.tools.cli library as a standard and well supported library.
- This contains the minimum configuration values required to start the service (e.g. PORT)
- The port value is also provided here because whilst configuration settings may be shared on the same machine, port must be unique between processes

### Configuration File

- This uses the cheshire library as a very well supported and widely-used library.
- This contains all other configuration of the application
- This contains values which  may be shared between multiple executions
- This uses clojure.spec for validation because validating a configuration file can be complex but when wrong, it is a developer issue so the error messages should err on the side of detail over readability
- Selected json for widespread use though edn would possibly have more utility.

Raw paths are avoided outside of configuration (though some rich comment blocks and tests use them).

## Logging

- Logging uses slf4j and logback due to their wide-usage
- println is still used for startup issues for quick feedback and because the logging configuration may not have been configured at this point or may have had issues

## Continuous Integration

- CircleCI is used for continuous Integration for simplicity of setup and ability to store Infrastructure as Code

## Performance

In small `take` values and small download sizes the difference between map and pmap when downloading the images is small (leaning slightly towards pmap).

When these numbers increase however, the difference grows dramatically:

| function | elapsed for 5 executions 20 images (ms) | Avg (ms) |
| -------- | --------------------------------------- | -------- |
| map      | 15470                                   | 3094     |
| pmap     | 215                                     | 43       |

pmap has the added advantage of having downloaded/transformed images available asap.

## Rich Comment Blocks

Rich comment blocks `(comment ,,,,)` can be found at the bottom of some files. These contain useful helper calls which act as documentation for how the namepace should be used and are also useful operations to call when working on the repl. They must be valid Clojure code but do not run on application execution. 

## Testing

- clj-test was used because it is part of the standard library and has wide comparability (Ed: including with kaocha which I use)
- Tests mostly represent Happy-Path testing
- (Ed: I don't have a lot of experience with large clojure projects. Testing for unusual cases feels a little less natural and idiomatic with Clojure. Similarly, there are some *difficult to test* sections of the code that in other languages would be tested with mocks but not sure how to deal with this in Clojure.)
- There is an integration test that tests that given a previously retrieved input atom-data we can extract all the correct urls. These urls are unlikely to be usable forever so should not be relied on for downloading.
- The improve-testability branch contains some experiments in making the code more testable

## Routes/Controllers/Library

The design is that the routes has the bare minimum code for routing. It delegates out to relevant controllers.

Controllers are responsible for parameter validation, delegating to library code and translating results into responses.

Library code should be unaware that is is being called via a web service. No code should be thinking of web requests as input and web responses as return values

## Interop namespaces

Where possible code which interacts with the disk or java classes directly are placed in the interop 

## Feed format

- Uses the json format from the Flickr feed because json is a well supported and simple format.
- (Ed: The git log shows that in some early haste I missed the fact that json was an option. Most of the work was completed using hickory to read the atom text and parse the html which was much more complex. It didn't take long to replace this with json once I realised.)

## Known Issues

(These issues may be resolved at a later date, but due to time constraints persist)

- There is no error handling for if the service fails to get the atom data.
- Despite checking for the "jpeg" attribute, some urls seem to point to mp4s. This requires further investigation.

## TODO

(These are improvements that could be made but due to time contraints have not been done. These are unrelated to known issues)

- The cli management should be pulled out of `flickr-fetcher.clj` into possibly a `cli` namespace leaving `flickr-fetcher` as only the main delegator.
- Where applicable convert keywords to namespaced keywords
- Look for a library to handle the request parameter validation rather than using hand-cut functions
- Make the *difficult to test* code more testable.
- Improve docker support for starting a repl and running the tests (Share with CircleCI configuration?)