## Project execution

The flow of the project can be described as such:

1. After the user executes the program (either through an input file or the CLI), input arguments are parsed to generate the program configuration to be ran.
2. If any parameters are missing, these are completed during the parsing.
3. Once arguments are parsed, the chosen environment and agent are instantiated in this order - since agents might need the observation and action space shapes to be properly configured. The final program configuration (determined after parsing) is printed in the terminal window which is running the program.
4. The basic RL training loop is executed. The loop is interrupted after a fixed number of steps until the program completes all episodes for evaluation periods, in which training is stopped and evaluation results are saved in order to gauge model/agent performance.
5. If the technique being ran is H-Values/Belief Map, it is executed during agent training.
6. After the end of training, the model is saved.
7. If the technique being ran is VIPER, the program starts training the Decision Tree Agent using an imitation learning loop. An image is generated for the resulting decision tree.
8. The program saves ending evaluation plots along with other results and ends execution.

## Results

Every program execution generates an "evaluation results" plot:

![Blackjack-v1_evaluation_results](https://github.com/mateuslevisf/xrl-pucrio/assets/54584026/d9f44a73-d58b-4e3c-89c9-8309a4039228)

Running the H-Values technique generates Q-Values and H-Values table plots:

<img src="https://github.com/mateuslevisf/xrl-pucrio/assets/54584026/b8715f23-8f52-4994-b6d4-116342e85327" alt="blackjack_q_values" width="600"/>
<img src="https://github.com/mateuslevisf/xrl-pucrio/assets/54584026/3371c7b4-5270-4599-85a9-3498fbf62b3d" alt="blackjack_h_values" width="600"/>

Running the VIPER technique generates an image of the resulting Decision Tree as a .png file.

DQN-based agents are saved as .pyt (PyTorch) files.