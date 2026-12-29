# Automated Testing

Device Detection automated testing follows the guidelines set out
in [Pipeline Automated Testing](../pipeline-specification/automated-testing.md)
and the general comments made there are not usually repeated here.

## Device Detection Cloud Engine

Testing of several
parts of the operation of the Cloud Engine might require access to a
remote server and hence the tests can appear more as integration tests
than unit tests.

The Java reference implementation doesn't provide a stub server and doesn't
approach testing by processing of canonical JSON examples, so does require
a remote server. Some parts of testing are carried out using mocks.

- Test for correct return of values with known Resource Key
- Test for correct operation when Resource Key doesn't contain correct Properties
- Test for correct operation on transient network failure

A test of the Cloud Engine checks the Properties its Resource Key grants, as
the `accessibleproperties` answer lists them, and never the columns of a data
CSV or the whole Property list in the metadata, because a new Property reaches
those before any Resource Key. A short fixed list of Properties that every
test Resource Key must have, DeviceType and IsMobile, stays a hard failure, so
a Resource Key that loses access fails the test. A test of the On-premise
Engine that finds a Property without a typed getter keeps failing, because a
missing getter is a real gap, so the change that adds the getters for a new
Property is merged before the data file that carries it.

General tests

- Test for correct operation when data is not available in this tier
- Test for availability of typed getters for Properties
- Test for correct operation of Evidence keys

## Device Detection On-premise Engine

Carry out similar tests to Cloud Engine, in addition

- Test for correct operation of SWIG
- Test for correct operation of performance configuration
- Test for correct operation of data tier
- Test a request that has a Web Bot Auth signature, using a data file with the
  pseudo header for it (`Signature` and `Signature-Input`). `IsCrawler` should be
  true, and the two headers should be in the accepted Evidence

## Examples

Testing of examples is strongly RECOMMENDED, at least to assess whether they
compile and can be run. It's usually not practical to assess the correctness
of any output from tests of examples.
