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

**Actor**: Student with basic knowledge of software/programming but novice to Reinforcement Learning/XRL

**Precondition**: Must have basic knowledge of Git and Python software running

**Steps**:
* Gets local copy of project code either by downloading ZIP or cloning the repository
* Installs program through commands available in README.md and/or Instruction wiki page
* Runs project with following command in order to use H-Values with a DQN:

```
python xrlpucrio.py -t 'hvalues' -d
```

* Sees log in terminal telling him that the H-Values technique is not implemented for DQN, so program runs using Q-Learning agent instead

**Termination**: Program executes successfully but not with desired configuration

**Issues**:
* `DQNAgent` class must be adapted to calculate H-Values
* `xrlpucrio.py` must be adapted to not automatically change arguments in such a case

***

### Use case 4: Student who wants to run VIPER with a Q-Learning (non deep) agent

**Actor**: Student with basic knowledge of software/programming but novice to Reinforcement Learning/XRL

**Precondition**: Must have basic knowledge of Git and Python software running

**Steps**:
* Gets local copy of project code either by downloading ZIP or cloning the repository
* Installs program through commands available in README.md and/or Instruction wiki page
* Runs project with following command in order to use H-Values with a DQN:

```
python xrlpucrio.py -t 'viper' 
```

* Sees log in terminal telling him that the VIPER is not implemented for Q-Learning agent, so program uses DQNAgent instead

**Termination**: Program executes successfully but not with desired configuration

**Issues**:
* `viper.py` file must be adapted to work with Q-Learning (not deep) learning results
* `xrlpucrio.py` must be adapted to not automatically change arguments in such a case