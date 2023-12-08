This Wiki serves as both a general guide for the project and as the final report for the INF2102 subject of the PUC-Rio Department of Informatics MSci program, through which this project was developed.

# Description

This repository was created for the INF2102 discipline in the PUC-Rio Informatics M.Sci program. The goal of this project is to serve as both a basic introduction to the explainable reinforcement learning (XRL) world and a sandbox for other XRL students/researchers to try out running XRL techniques with as little pre-running work as possible. This was done through the implementation of two different XRL techniques (Belief Maps and VIPER) in a single codebase with non-technique-specific functions and classes being as generic as possible.

## Features

* Implementation of two XRL techniques:
    * Belief Map/H-values, from the [What Did You Think Would Happen? Explaining Agent Behaviour Through Intended Outcomes](https://arxiv.org/abs/2011.05064) paper;
        * Implementation is inside `QAgent` class
    * VIPER technique, from the [Verifiable Reinforcement Learning via Policy Extraction](https://arxiv.org/abs/1805.08328) paper.
        * Implementation is inside `viper.py` file in `utils` folder
* Two available Gymnasium environments:
    * [Blackjack](https://gymnasium.farama.org/environments/toy_text/blackjack/)
    * [Cart Pole](https://gymnasium.farama.org/environments/classic_control/cart_pole/)
* Q-Learning and Deep Q-Learning Network agents can be trained and evaluated regardless of XRL techniques
* Model and technique configuration via CLI arguments or JSON file input
* Generic Agent and Environment classes to ease future expansions

## Wiki Index

* [Architecture](https://github.com/mateuslevisf/xrl-pucrio/wiki/Architecture) - how the project works, i.e. how classes are related and general flow of execution.
* [Instructions](https://github.com/mateuslevisf/xrl-pucrio/wiki/Instructions) - detailed instructions on running and using the project.
* [Pre-development](https://github.com/mateuslevisf/xrl-pucrio/wiki/Pre%E2%80%90development) - project goals and requirements.
* [Structure](https://github.com/mateuslevisf/xrl-pucrio/wiki/Structure) - Description of folders and files.
* [Use Cases](https://github.com/mateuslevisf/xrl-pucrio/wiki/Use-Cases) - Example use cases.