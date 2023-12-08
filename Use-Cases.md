## Successful

1. Researcher who wants to investigate technique implementations

Suppose there is a user with basic knowledge of the Reinforcement Learning area who is looking into the area of Explainable Reinforcement Learning (XRL). They have read both of the source papers for this project and are now looking into implementations. 

By accessing the repository of this project, they can look at the source code - more specifically the "QAgent.py" and the "viper.py" files - in order to explore possible implementations of the techniques that are different from the original source codes. They will find the code is more modular and generic than the original paper source codebases, since they suffer of the problem commonly found in RL projects of being extremely specific to a given environment or agent implementation. They will not need to install the project to look at the code, though they can download it in order to investigate code through their preferred code editor.

2. Student who wishes to test out RL models/techniques

Suppose there is a Computer Science student who is just starting out their studies of Reinforcement Learning. A problem with RL tutorials and lessons is that they are commonly designed with the idea of applying a single technique in a single environment (i.e. SARSA in Atari Pong). This makes generalizing the code not much of a priority. 

In this repo, basic classes for RL such as the classes for agents (Agent) and environments (EnvironmentInstance) were made to be as generic as possible and were expanded through subclasses (such as QAgent/DQNAgent andBlackjackEnvironment/CartpoleEnvironment). So the student can not only look at the implementation but also install and run the projec through the commands available in the README file plus the [technique]_args.JSON files with little prior knowledge of the RL subjects. This is possible since XRL techniques are just RL techniques augmented to be "explainable", which will also help the students in understanding what the model is doing in each program execution.


## Problematic

1. Student who wants to run H-Values/Belief Map XRL technique on DQN

Suppose the same student as of successful use case 2 who now wants to test out the Belief Map/H-Values technique on a Deep Q-Learning network. Currently, this is not supported. The H-Values/Belief Map technique is only fully implemented for the regular (non-NN using) Q-Learning agent, so the program automatically ignores the "-deep" flag used by the student through the CLI. A log is shown to the user that since the Belief Map technique is not implemented for a DQN, the model will be trained normally on the chosen environment and will generate evaluation results, but will not generate Belief Map/H-values specific plots.

2. Student who wants to run VIPER with a Q-Learning (non deep) agent

Suppose the same student as of successful use case 2 who now wants to test out the VIPER technique on a Q-Learning (not DQN-based) agent. Currently, the VIPER technique depends on the use of a DQN Agent. Thus, a log is shown to the user in the terminal window where the program is running with the following message: "You are running the VIPER technique, so the agent will use a DQN. The VIPER technique is not implemented for Q-Learning agents.". Thus, the user will be able to see the results of the VIPER technique, but with a different type of agent. It is currently impossible to run the VIPER technique with a non-deep agent.