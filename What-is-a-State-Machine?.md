# Introduction to State Machines

Trawling through Github and many other resources, you find many projects that are described as State Machines. Almost all of the ones I have looked at are generally concerned with State Transitions, a subject of great interest when implementing systems designed to follow business rules.

The state machine in this project harks back to lower level implementations, such as operating systems. For an example of a classic state machine (SM) see my MUSE project in this repo. The [master](https://github.com/museadmin/muse/blob/master/muse_root/master/system/master) and slave SMs are implemented using infinite loops of conditional statements that check for specific events and then implement logic for handling them.

Much the way the operating system you are using to read this page does. Your OS is sitting in an infinite loop looking for messages coming in about events like mouse clicks and key presses, incoming emails or push notifications etc.

If you are familiar with defining event handlers in high level languages like Java and C++ you will know that under the hood, your code is being inserted into just such an infinite loop. 

## Advantages
You can't beat a good state machine for implementing event driven code in a procedural language. As such is it widely implemented in micro-controller based systems, often driven by low level interrupt handlers that set variables (action flags) in a SM loop.

## Disadvantages
If you follow the link to the master in the MUSE project above, and search the page for the string **if m_read_action**, you will see that 33 conditional statements form the backbone of the event handling methods implemented in the automation harness it is implementing.

Each conditional statement checks to see if a specific event has happened, or a specific state has been achieved, and if so, actions the handler for it.

This is fine when your developing a one off project like MUSE, but cumbersome if you then want to implement another and have to create yet another main control loop for it. 

While MUSe was implemented using multiple reusable support libraries, the main control loop itself is cumbersome and customised to the specific project.

## Methodology

The actions defined in the main loop can be triggered in a number of ways:

* Persistent Actions - Always true, they perform housekeeping chores like looking for new messages in the queue.
* Event Driven Actions - Triggered in response to an event, typically an incoming message.
* Initialisation Actions - Set to fire each time the main loop is traversed until they confirm that the system is initialised properly. 

### Initialisation
Here is an example from MUSE where an action to see if all slaves have started up and sent a message back to the master to register the fact that they are waiting for commands:

```bash
    #======================================
    # Check if all slaves are running
    #======================================
    if m_read_action "VERIFY_SLAVES_REGISTERED" 
    then
        if m_verify_slaves_registered
        then
            [[ ${M_LOG_LEVEL} == "DEBUG" ]] && m_log_msg "MASTER - All slaves registered" "INFO"
            m_write_action "SKIP" "VERIFY_SLAVES_REGISTERED"
            m_write_state "TRUE" "SLAVES_REGISTERED"
            m_write_action "ACT" "UPDATE_RUN_SCREEN_FOOT"
        fi
    fi
```