# Introduction to State Machines

Trawling through Github and many other resources, you find many projects that are described as State Machines. Almost all of the ones I have looked at are generally concerned with State Transitions, a subject of great interest when implementing systems designed to follow business rules.

The state machine in this project harks back to lower level implementations, such as operating systems. For an example of a classic state machine (SM) see my MUSE project in this repo. The [[https://github.com/museadmin/muse/blob/master/muse_root/master/system/master|master]] and slave SMs are implemented using infinite loops of conditional statements that check for specific events and then implement logic for handling them.

Much the way the operating system you are using now does. Your OS is sitting in an infinite loop looking for messages coming in about events like mouse clicks and key presses, incoming emails or push notifications etc.

If you are familiar with defining event handlers in high level languages like Java and C++ you will know that under the hood, your code is being inserted into just such an infinite loop. 

## Advantages
You can't beat a good state machine for implementing  