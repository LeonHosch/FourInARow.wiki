Welcome to the FourInARow wiki!

# Todo

## Next Steps

- [mandatory] Python Type Annotation usage for all function, methods, variable, class attributes, parameter and return value declarations and initializations
  - Single Responsibility Principle, Statical Type Checking
  - https://docs.python.org/3/library/typing.html
  - Note The Python runtime does not enforce function and variable type annotations. They can be used by third party tools such as [type checkers](https://docs.python.org/3/glossary.html#term-static-type-checker), IDEs, linters, etc.
- [mandatory] Gherkin as a test specification, requirements description, acceptance criteria for feature development
- [mandatory] SW Architecture
  - Python logging library usage
    - https://docs.python.org/3/library/logging.html#module-logging
  - module splitting
    - Board representation (board.py, test/test_board.py)
    - config handling like TOML, YAML, JSON, XML
      - https://docs.python.org/3/library/tomllib.html#module-tomllib
        - Added in version 3.11 to Python std libs.
  - [optional, convenience, giving a bit more complexity and dependency to other module] command line interface
    - https://docs.python.org/3/library/argparse.html
  - [stretch goal, but basic functionality] implementation of players
    - human player (capable playing either one or the other side)
    - random player
    - minimax player (alpha-beta-search, negamax variant)

## Follow up

- [mandatory] VSCode Extensions
- [mandatory] Shift Left, Fail Early
- SW Architecture
  - [mandatory] Interfaces or Abstract Classes for engines
  - [stretch goal] implementation of players
    - Reinforcement Learning
    - MCTS/UCB applied to trees (UCT) player
    - AlphaZero
    - neural network / ML player
      - What are well selected features in our scenario?
      - Automatic feature detection
      - Design of a Neural Network, Input Layer, Hidden Layer, Output Layer
    - Zero-Knowledge-ML-Player
    - other approaches?
- [mandatory] Clean Code approaches and refactor
  - Follow SOLID, SRP, OCP, LSP, ISP, DIP
  - DRY, KISS, ...
- [evaluation and knowledge building] Where does it make sense to batch script vs. procedural programming vs. Object orientation vs. Functional Programming ?
- [evaluation and knowledge building] when to use which root cause search approach?
  - Logging analysis (during runtime, post mortem),
  - Application debugging (break points, stepping through code, watches)
  - write unit test for current feature to be implemented or check current behavior
  - write unit test before implementation to specify expected behavior
- [mandatory] TDD
- [evaluation and knowledge building] BDD (Python Behave)
- [evaluation and knowledge building] Functional Programming (FP) in Python -> Code rewrite or refactoring
