Welcome to the FourInARow wiki!

# Changelog

* initial commit (Four in a Row running in console version for one human player and random AI player)
* First GitHub Action on community runner (Pylint as a build step to include in a development tool chain) 

# Todo

## Next Steps

* Remove PyLint warnings (Linter warnings)
* create AUTHORS, LICENSE, CHANGELOG, README.md
* SuperLinter (not just Linting, add Code Formatters) as a GitHub action
    * Pylint, Black, Flake8, Ruff, Linting MD, toml, json, yaml, jscpd, ...
* Dependabot (Vulnerability alerts, invalid / insecure tooling, baseline configuration checking)
* pip requirements.txt (to point to pdm with standard Python tools)
* pdm (package and dependency management, configuration management of Python packages)
    * for all other Python packages than PDM itself
* application debugging (prefer debugpy over deprecated python debugger)
    * https://code.visualstudio.com/docs/python/debugging
    * launch.json : "type": "debugpy" instead "type": "python"
* unittest, Pytest
* coverage analysis (line coverage, branch coverage, function coverage, module coverage)
* run tests and coverage analysis as a GitHub action

## Follow up

* SW Architecture
    * Python logging library usage
    * module splitting
        * move generator (legal moves)
        * separate player or engine interface
        * config handling like TOML, YAML, JSON, XML
        * game history (iterate through history to replay)
    * command line interface
    * implementation of players
        * human player (capable playing either one or the other side)
        * random player
        * minimax player (alpha-beta-search)
        * MCTS/UCB applied to trees (UCT) player
        * neural network / ML player
        * Zero-Knowledge-ML-Player
        * other approaches?
* Clean Code approaches and refactor
    * Follow SOLID, SRP, OCP, LSP, ISP, DIP
    * DRY, KISS, ...
* Shift Left
* VSCode Extensions
* Where does it make sense to batch script vs. procedural programming vs. Object orientation vs. Functional Programming ?
* Gherkin as a test specification, requirements description, acceptance criteria for feature development
* when to use which root cause search approach?
    * Logging analysis (during runtime, post mortem),
    * Application debugging,
    * write unit test for current feature to be implemented or check current behavior
    * write unit test before implementation to specify expected behavior
* TDD
* BDD (Python Behave)
* Functional Programming (FP) in Python -> Code rewrite or refactoring
