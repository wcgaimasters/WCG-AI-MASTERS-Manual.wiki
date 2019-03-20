[Previous Page - Section 3 - Development Guide](WCG-AI-Masters-Development-Guide)
***

## Section 3 - Player Program Development Guide (C++)

> **In WCG AI Masters, the data provided by the simulation program are pre-modified in a way that you do not need to consider whether you are Team A or Team B. All coordinates and images are rotated by π and the robot marker colors are swapped to make your team Red and located on the left side of the field. You can always assume that your team is Red and located on the left side whether you are Team A or Team B, or whether it is first half or second half.**

### 1) Communication Module
In WCG AI Masters simulation, the program simulating the soccer game and applying rules is separated from two player programs controlling the robots. **The simulator program sends the game information such as game status, scores, coordinates to the player programs and the player programs send the robot control signal to the simulator program that will apply the request to the robots in the simulator.** To do this, a communication module using WAMP protocol is set and implemented. On player program’s side, the ‘examples/common/ai_base’ scripts are the implementation of the communication module and used throughout all the examples provided. **Thus, the player program developers need not to know details of the communication module and start from the implementation of virtual methods called by the module throughout a game.** As you can see in any of [CmakeList.txt](https://github.com/wcgaimasters/examples/blob/master/player_skeleton_cpp/CMakeLists.txt) file stored in C++ example directories, the example programs follow C++14 standard. The communication module may not work in other standards that if you wish to use another standard, you may need to revise the communication module.

### 2) Virtual Methods
There are three virtual methods that are called throughout a game. The developer should implement these methods to make a player program that manages a team. [player_skeleton.cpp](https://github.com/wcgaimasters/examples/tree/master/player_skeleton_cpp/player_skeleton.cpp) provides a skeleton implementation of the virtual methods. The explanations provided below are based on the example skeleton program.

**2-1. Virtual Method ‘init()’**

The virtual method ‘init()’ is called **only once** right after the communication module succeeds in connecting to the simulation program. **Here, the program can initialize some parameters, load necessary data from other files, etc.** Note that you need to define variables outside of this method to be accessible in other virtual methods. This method should be used for initialization of variables only. Since the skeleton program has nothing to initialize, this method is empty in [player_skeleton.cpp](https://github.com/wcgaimasters/examples/tree/master/player_skeleton_cpp/player_skeleton.cpp). You can check how variable initializations are done in other examples such as [general_frame-skip.cpp](https://github.com/wcgaimasters/examples/tree/master/general_frame-skip_cpp/general_frame-skip.cpp) and [general_image-fetch.cpp](https://github.com/wcgaimasters/examples/tree/master/general_image-fetch_cpp/general_image-fetch.cpp).

**2-2. Virtual Method ‘update()’**

The virtual method ‘update()’ is called whenever the simulation program sends a new frame data to the player program. The new frame data is contained in the input data structure ‘f’ of this method. The contents of the frame data will be explained later in [3) Data Provided by the Simulation Program](WCG-AI-Masters-Development-Guide-Cpp-P2#3-data-provided-by-the-simulation-program). **Here, the program can check the new frame data received, decide what control signal to generate, and send the control signal back to the simulator.** The method to send the robot control signal will be explained later in [4) Robot Control Signal](WCG-AI-Masters-Development-Guide-Cpp-P3#4-robot-control-signal). The skeleton program simply makes all robots move forward at the maximum velocity available. For more complex controls, you can check [player_rulebased-A.cpp](https://github.com/wcgaimasters/examples/blob/master/player_rulebased-A_cpp/player_rulebased-A.cpp) or [player_rulebased-B.cpp](https://github.com/wcgaimasters/examples/blob/master/player_rulebased-A_cpp/player_rulebased-B.cpp) examples to see how the robots can be controlled.

Since the control period is set to 50 ms in WCG AI Masters, the simulation program will send a new data in each 50 ms as well and thus **this method is called in every 50 ms**. However, **if your ‘update()’ method consumes more than 50 ms, the successive calls of this method will be delayed**. As a result, the frame data facing in each ‘update()’ call will not be the most recent frame that your program may end up providing delayed control signals to the simulator. **To avoid this, you should implement a frame-skipping technique such as the one provided in [general_frame-skip.cpp](https://github.com/wcgaimasters/examples/blob/master/general_frame-skip_cpp/general_frame-skip.cpp) in case when your program consumes more than 50 ms in handling each frame.**
 
**2-3. Virtual Method ‘finish()’**

The virtual method ‘finish()’ is called **only once** after the game is over before the player program ends. **Here, the program can save any data recorded throughout the game.** The skeleton program simply makes a text file with a dummy content.

***
[Next Page - Section 3 - Development Guide (C++) (2/3)](WCG-AI-Masters-Development-Guide-Cpp-P2)