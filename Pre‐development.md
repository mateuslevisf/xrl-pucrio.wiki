## Goals

* Allow both novice and expert users to test XRL techniques
* Allow execution of multiple XRL techniques
* Allow execution of XRL techniques on multiple environments

## Functional requirements

1. The user must be able to train RL models on more than one environment.
2. The user must be able to use more than one XRL technique.
3. The user must be able to configure program execution with minute control over parameters.
4. The user must be able to run the program with minimal configuration if needed.
5. Program execution must generate assets for result evaluation by users.

## Non-functional requirements

1. There should be a generic agent class with basic policy-updating and action-selecting functionalities.
2. There should be a generic environment class with generic step and agent evaluation functionalities.
3. Parameter input files should be in JSON format for visual clarity and easy editing.
4. Program should save models after training.
5. Program should be able to load models in order to skip training if technique being appled is post-training.
