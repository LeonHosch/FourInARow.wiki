Welcome to the FourInARow wiki!

# Done

* SuperLinter (not just Linting, add Code Formatters) as a GitHub action
    * Pylint, Black, Flake8, Ruff, Linting MD, toml, json, yaml, jscpd, ...
    * include SuperLinter as a badge in README reflecting the current status
* run tests and coverage analysis as a GitHub action
    * Code Coverage badge and Test badge in README reflecting the current status

# Todo

## Next Steps

* Python Type Annotation usage for all function, methods, variable, class attributes, parameter and return value declarations and initializations
    * Single Responsibility Principle, Statical Type Checking
    * https://docs.python.org/3/library/typing.html
    * Note The Python runtime does not enforce function and variable type annotations. They can be used by third party tools such as [type checkers](https://docs.python.org/3/glossary.html#term-static-type-checker), IDEs, linters, etc.
* Gherkin as a test specification, requirements description, acceptance criteria for feature development
* SW Architecture
    * Python logging library usage
        * https://docs.python.org/3/library/logging.html#module-logging
    * module splitting
        * Board representation (board.py, test/test_board.py)
        * config handling like TOML, YAML, JSON, XML
            * https://docs.python.org/3/library/tomllib.html#module-tomllib
                * Added in version 3.11 to Python std libs.
    * command line interface
        * https://docs.python.org/3/library/argparse.html
    * implementation of players
        * human player (capable playing either one or the other side)
        * random player

## Follow up

* VSCode Extensions
* Shift Left, Fail Early
* SW Architecture
    * Interfaces or Abstract Classes for engines
    * implementation of players
        * minimax player (alpha-beta-search)
        * MCTS/UCB applied to trees (UCT) player
        * neural network / ML player
        * Zero-Knowledge-ML-Player
        * other approaches?
* Clean Code approaches and refactor
    * Follow SOLID, SRP, OCP, LSP, ISP, DIP
    * DRY, KISS, ...
* Where does it make sense to batch script vs. procedural programming vs. Object orientation vs. Functional Programming ?
* when to use which root cause search approach?
    * Logging analysis (during runtime, post mortem),
    * Application debugging (break points, stepping through code, watches)
    * write unit test for current feature to be implemented or check current behavior
    * write unit test before implementation to specify expected behavior
* TDD
* BDD (Python Behave)
* Functional Programming (FP) in Python -> Code rewrite or refactoring
