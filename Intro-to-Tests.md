# Good Tests
  * Should
    * be self contained: in order to pass shouldn't be preceded by manual/automatic execution of other tests/main/tools.
    * generate temporary files inside `target\` folder to follow [[Intro to Maven]] conventions. See [[Convention over Configuration]]
  * Should not
    * have absolute paths - not portable between devs' environments
    * not contain complex code:
      * no `if` - see [junit's Theories](https://github.com/junit-team/junit4/wiki/theories)
      * no `try`/`catch`

# Causes of Failed Tests
We investigate a failed test from the most probable cause to least probable
* most probable
  * bug in new test input
  * bug in new test code
  * bug in new code
* probable
  * bug in old test input
  * bug in old test code
  * bug in old code
* improbable
  * bug in library
  * bug in Operating System
  * bug in firmware
  * bug in hardware

# TDD - Test Driven Development

## TDD mantra
1. break/add a test
2. fix the test (hack the fix)
3. cleanup ([[Refactor]] to reduce [[Technical Debt]])
4. repeat from 1

## Why tests are helpful
* good upfront design
* focus on what is to be solved
* focus on next dev session if the session was finished by locally breaking a test