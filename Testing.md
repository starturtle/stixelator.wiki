This page contains research related to testing.

# Test Environments
## Criteria

- Setup
  - Is simple enough to come without additional dependencies, or
  - Is easy to set up for use during [[GitHub Actions]]
  - Plays nice with CMake
- Use Cases
  - Plays nice with Qt/Qml
  - Plays nice with OpenCV
  - Supports unit testing
- C++ Syntax supported for unit tests
- Nice output formatting
- Open Source
  - Can be used without inferring GPL
  - Can be used without license cost
- Minimally invasive
  - Doesn't require test harness code in production code
  - Doesn't require an overly large amount of further dependencies on the production outcome

## Search Results

- [CppUTest](http://cpputest.github.io/) 
- [sTest](https://github.com/greg-white/sTest)
- [Rexo](https://github.com/christophercrouzet/rexo)
- [lest](https://github.com/martinmoene/lest)
- [gtest](https://github.com/google/googletest)
- [doctest](https://github.com/onqtam/doctest)
- [CppTest-lite](https://github.com/doe300/cpptest-lite)
- [Criterion](https://github.com/Snaipe/Criterion/)

All of the above are licensed under MIT or equivalent, and have CMakeLists or are header-only. 

The first version of this page was created during [issue #8](https://github.com/starturtle/one-bit/issues/8).