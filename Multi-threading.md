## Multi-threading
Every process run by a computer requires a program, the data corresponding to that program, and the context of execution for that program(*aka state of process*). **Threads** are the individual subprocesses within a program that are scheduled for execution. They also represent the lowest unit of processing. These threads have the capability of being executed separately from and in conjunction with other parts of the program or other processes. Threads used what is called a **Thread Control Block(*TCP*)** which contains all of the information about the thread that is required for the system to process it. For more information about threads refer to the resources below.

For RTTK, the goal is to use multi-threading throughout the entire tool in order to optimize efficiency. Multi-threading will allow tools to utilize multiple cores to process multiple threads which will reduce the amount of run time for certain tools. This will greatly reduce the amount of time that each multi-threaded tool takes to run. For example, without multi-threading, the TCP scan function of the Net Scan tool takes well over 1 to 5 minutes to scan a host for open ports, but when it is passed through the multi-threading function, it usually takes less than 30 seconds no matter how many ports you are scanning. The problem with the Python multi-threading function is that it is not designed to take in parameters for functions that utilize it. For this reason, we decided to use thread pooling which will allow us to pass parameter input into the function in addition to using multi-threading.


## Thread pooling
Thread pooling is a technique used by Python and other languages to allow parameters to be passed because each thread does not need to be assigned to a specific variable giving it the capability to accept varying input. The thread pooling functionality can be found in the `concurrent.futures` module in python and is incredibly helpful for creating cybersecurity tools that require fast processing and numerous flag inputs.


## Multi-processing
RTTK does not have multi-processing implemented, but it will be researched and used in the future to further increase the efficiency of the tools and make the user experience more optimal for hacking under pressure.

## Resources
- [Why should we use multithreading](https://www.youtube.com/watch?v=R4Oz8JUuM4s)
- [Multithreading in Python](https://www.geeksforgeeks.org/multithreading-python-set-1/)
- [Unlocking your CPU cores in Python (multiprocessing)](https://www.youtube.com/watch?v=X7vBbelRXn0&t=1s)
- - [Thread Pools](https://www.youtube.com/watch?v=IEEhzQoKtQU)