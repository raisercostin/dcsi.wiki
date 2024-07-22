Is best a commit to contain only a type of the following code changes. In this way someone can skip directly _unintersting_ ones

Code transformations are:
- simple
  * format/[[Reformat]] - changes only the white space: spaces, end of line, tabs, separators.
  * cleanup - changes documentation/comments, removal of dead code
  * reorderings - changes on the order of imports, functions, class definitions
- refactorings - no intention to change the execution behavior
  * [[Refactoring]] - Changes that preserve the behavior as checked usually by tests. Usually followed by a bugfix/feature.
- complex - there is intention to change the execution behavior
  * bugfix - Changes on code/test that make some tests pass.
  * feature - Changed on code/tests made through adding new code: see [[Open Closed Principle]]
  * restructure - any code change.
- to classify 
  * merge
  * rebases

Se also changelog - https://keepachangelog.com