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

This Ruby version of a State Machine implements the action handlers as plugin modules that can be included as Ruby Gems. Thereby creating a simple, clean, and easily customisable implementation.

## State Machine Methodology as Implemented in the MUSE Automation Harness

The actions defined in the main loop can be triggered in a number of ways:

* **Persistent Actions** - Always true, they perform housekeeping chores like looking for new messages in the queue.
* **Event Driven Actions** - Triggered in response to an event, typically an incoming message.
* **Initialisation Actions** - Set to fire each time the main loop is traversed until they confirm that the system is initialised properly. Typically they inhibit the firing of persistent actions until the STATE of the SM is READY_TO_RUN.

### Initialisation Actions
Here is an example from MUSE of an action to see if all slaves have started up and sent a message back to the master requesting it registers the fact that they are now running and waiting for commands:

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

This is a typical example of an action being handled. When the state machine, (the master) was initialised, it had an action set to launch all of the slaves running on remote servers that were going to be called in the run. The action above checks if they have all sent back a message saying that they are ready to go.

This handler calls the function **m_verify_slaves_registered** which returns **true** if they have all registered. If that's the case, the handler sets its own action flag to **SKIP** 

```
m_write_action "SKIP" "VERIFY_SLAVES_REGISTERED"
``` 
so that it doesn't fire again. 

Next it sets the **state** to 
```
m_write_state "TRUE" "SLAVES_REGISTERED"
``` 
so that the state of the SM is recorded in case we need to start in recovery mode amongst other reasons. 

It then sets an action 
```
m_write_action "ACT" "UPDATE_RUN_SCREEN_FOOT"
``` 
This action updates the screen with the status to show the user that all of the slaves have started successfully and sent in a message to that effect.

The action UPDATE_RUN_SCREEN_FOOT would in turn disable itself each time it fired to ensure that the screen is only updated on request by other event handlers.

### Persistent Actions

An example of a persistent action is one to check if any new messages have appeared in the queue:

```bash
    #======================================
    # Check the in_pending dir for msgs and
    # write to msgs table in db
    #======================================
    if m_read_action "CHECK_MSGS"
    then
        if m_check_msgs_in_pending
        then
            m_write_action "ACT" "PROCESS_MSG_Q"
            [[ ${M_LOG_LEVEL} == "DEBUG" ]] && m_log_msg "MASTER - MSG's found in in_pending dir" "INFO"
        fi
    fi
```

You can see that this is a persistent action because it never disables itself. Rather it sets the action PROCESS_MSG_Q to fire instead.

### Event Actions
An example of an event driven action is the action to handle an incoming message informing the master that a non fatal error occurred on a slave.

``` 
    #======================================
    # Internal non fatal error in Slave
    #======================================
    if m_read_action "HANDLE_NON_FATAL_ERROR"
    then
        #======================================
        # Log the error msg.
        # Update the report summary
        #======================================
        m_get_payload_from_state_machine "HANDLE_NON_FATAL_ERROR" SM_ERR_MSG
        m_log_msg "MASTER - Non fatal error received. (${SM_ERR_MSG})"  "ERROR"
        m_write_action "SKIP" "HANDLE_NON_FATAL_ERROR"
        m_write_state "TRUE" "ERRORS_OCCURRED"
    fi
```

This action reads the error message from the payload in the inbound message and writes it to the log. Then sets its own action to SKIP and writes a state of ERRORS_OCCURRED to the state table.

This means that when MUSE shuts down it sees the state ERRORS_OCCURRED and creates a summary errors report that contains the error msg/s etc.
