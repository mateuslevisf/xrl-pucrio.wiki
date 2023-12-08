Each section of this page refers to a folder in the project; secion titles link to the corresponding section in the GitHub Code page.

## [agents](https://github.com/mateuslevisf/xrl-pucrio/tree/main/agents)

An `Agent`, as defined in the `agent.py` file, is a class that holds base functions for an agent in a Reinforcement Learning context. The agent can output an action to an input observation and then be updated with the resulting reward and next observed state. All agents should inherit from the base `Agent` class and since each function can have very different behaviours depending on the policy the agent uses, most functions by default raise an `NotImplementedError`.

The `q_agent.py` and `dqn_agent.py` hold, respectively, an agent that uses Q-Learning and an agent based on a DQN (Deep Q-Learning Network). Both function very similarly. Note that the `QAgent` class is developed to be able to generate H-Values if one is using that technique, but the `DQNAgent` is not.

The `decision_tree.py` agent uses a Decision Tree for action selection. It was designed for use in the VIPER technique, though one can try using it as its own agent by adapting it a little (though this is not implemented by default in the project).

## [environments](https://github.com/mateuslevisf/xrl-pucrio/tree/main/environments)

An `Environment`, as defined in the `env_instance.py` file, is a class that holds base functions for an environment (more specifically a [Gymnasium](https://gymnasium.farama.org/) one) in a Reinforcement Learning context. The most important class function is the `loop`, which holds the code for a basic Reinforcement Learning training loop (with evaluation rounds every `evaluation_interval` episodes). Another important function is `evaluate`, which holds a loop similar to the `loop` function but without training, serving to quickly generate a summary of the performance of an agent. The `generate_plots` function generates a simple line plot showcasing the performance of the agent in the evaluation periods of training.

The `blackjack.py` and `cartpole.py` files hold classes that inherit from the base `Environment` class described above but expand the functions to allow usage of the Blackjack and Cart Pole Gymnasium environments. In particular, the `Cartpole` class wraps the base `Environment` class in order to discretize the observation space and allow the use of the DQN and Q-Learning RL methods.