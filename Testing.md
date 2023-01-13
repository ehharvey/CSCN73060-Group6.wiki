This project requires performance testing.

# Test frameworks
We need to use a test framework to perform unit tests. We have several options.

We have used MsTest before, but it has several limitations. Emil thinks we should explore using a different test framework.

## Options:
* Catch
* GoogleTest
* Boost.Test (part of Boost)

### Catch
Header-only (e.g., Crow). Easy to set up. It has limited mock support (we'll need to incorporate GoogleMock)

### GoogleTest
Emil has used this before. This is more tricky to set up (it may cause us to abandon Visual Studio). It comes with GoogleMock.

### Boost.Test
Part of Boost, so if we want Boost for other things, we'd get Boost.Test as well.

# Issues
* Homogenizing test environments
* Automating tests
* Collating test results to a single pane


# Brainstorming
* GitHub Actions will need a self-hosted runner
* Refactoring might be needed