## Successful

### Use case 1: Researcher who wants to investigate technique implementations

**Actor**: Researcher with basic knowledge of Reinforcement Learning subject and code

**Precondition**: Must have read the source papers of the techniques implemented in the project

**Steps**:
* Gets local copy of project code either by downloading ZIP or cloning the repository
* Opens code through preferred code editor
* Opens project files `QAgent.py` and `viper.py` in order to look at implementations of Belief Map/H-Values and VIPER techniques respectively

**Termination**: Researcher ends use of project after investigation or installs in order to initiate testing use case

***

### Use case 2: Student who wishes to test out RL models/techniques

**Actor**: Student with basic knowledge of software/programming but novice to Reinforcement Learning/XRL

**Precondition**: Must have basic knowledge of Git and Python software running

**Steps**:
* Gets local copy of project code either by downloading ZIP or cloning the repository
* Installs program through commands available in README.md and/or Instruction wiki page
* Runs project with basic configurations with following command:

```
python xrlpucrio.py
```

* Waits until project finishes running H-Values technique on Blackjack environment, following execution through printed logs in terminal window

**Termination**: Execution results are saved in ``results`` folder and are opened by user for investigation

***

## Problematic

### Use case 3: Student who wants to run H-Values/Belief Map XRL technique on DQN

Suppose the same student as of successful use case 2 who now wants to test out the Belief Map/H-Values technique on a Deep Q-Learning network. Currently, this is not supported. The H-Values/Belief Map technique is only fully implemented for the regular (non-NN using) Q-Learning agent, so the program automatically ignores the "-deep" flag used by the student through the CLI. A log is shown to the user that since the Belief Map technique is not implemented for a DQN, the model will be trained normally on the chosen environment and will generate evaluation results, but will not generate Belief Map/H-values specific plots.

***

### Use case 4: Student who wants to run VIPER with a Q-Learning (non deep) agent

Suppose the same student as of successful use case 2 who now wants to test out the VIPER technique on a Q-Learning (not DQN-based) agent. Currently, the VIPER technique depends on the use of a DQN Agent. Thus, a log is shown to the user in the terminal window where the program is running with the following message: "You are running the VIPER technique, so the agent will use a DQN. The VIPER technique is not implemented for Q-Learning agents.". Thus, the user will be able to see the results of the VIPER technique, but with a different type of agent. It is currently impossible to run the VIPER technique with a non-deep agent.