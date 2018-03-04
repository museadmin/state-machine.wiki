# Welcome to the state-machine wiki!

# Introduction

The state-machine Gem is a general purpose state machine implemented in such a way as to be easily extensible by the addition of "Action Packs" that tailor it to handle different requirements. When referring to the state-machine processing events, it will be referred to as an Action hub.

The intention is to provide a mechanism for linking together – and handling events in – widely different systems / applications. It is intended in a way to provide the same function as the brain. Not that it is another AI project, but in the sense that it links together a wide variety of sensory inputs and uses a common messaging framework to implement event handling for them.

[[https://github.com/museadmin/state-machine/blob/master/lib/state/wiki/img/human_senses.png|alt=brain]]

The senses are sensed via transducers and converted into messages – nerve impulses – by custom hardware. E.g

## The Ear:

An array of hairs of different lengths vibrate at given frequencies and are connected to nerves. When the frequency is heard, the nerve attached to that hair fires an impulse that is routed to the part of the brain that handles sound.

## Touch:

Somatosensory system converts pressure, vibration, heat, pain etc. into the same kind of nerve impulses.

Whether or not a given impulse is perceived as sound or touch is decided by the routing mechanism that ensures that a sound impulse is received by the parts of the brain that process sound, while touch is routed to the section of the brain that deals with that specific sensory input. E.g it came from a finger tip or a toe.

## Synesthesia: 
It is hypothesised that we are all born able to taste sounds and hear smells etc. because we have random wiring in our brain that atrophies over time. Leaving us with an ‘agreed’ set of senses.

## Context:
Each impulse carries:
* Source
* Payload

The source tells the brain that it is our finger trapped in the door, not our nose. While the payload carries information, such as the intensity of the pressure the door is exerting on the finger. The brain then translates this information into a message about pain and sends that information to the part of the brain that will handle freeing our finger and sobbing uncontrollably.

# The Action Hub - Borrowing from the nervous system

Although the state-machine Gem is designed to be a generic stand alone component, it is used here to implement event handlers for widely disparate systems. As such it will from here on be referred to as an "Action Hub".

* The Action Hub is not AI
* It sits at the center of a network of incoming signals that all share the same format, just like the brain does at the center of the nervous system.
* The Hub is designed to provide a single event handling mechanism for widely differing – _or not_ – inputs.
* The Hub is generic, with its functionality being extended by the addition of “Action Packs” that follow the same simple design. 

So in the context of the model introduced above, the actions are the either the transducers that do the sensing, or the handlers that process the sensed event, while the messages are the nerve impulses. Whether or not the action is a transducer or a handler is covered in the section on Action Packs...

## Message format:
All messages received by the action hub are recorded in the control database in the messages table:

```sql
  CREATE TABLE messages (   
    id CHAR PRIMARY KEY,   
    sender CHAR NOT NULL,        -- Hostname of sender   
    action CHAR NOT NULL,        -- The action to perform   
    activation CHAR DEFAULT 0,   -- Act on or Skip the action   
    payload CHAR,                -- Optional payload   
    ack INTEGER DEFAULT 0,       -- ack sent   
    date_time CHAR NOT NULL,     -- Time sent   
    direction CHAR DEFAULT 'in', -- In or outbound msg   
    processed INTEGER DEFAULT 0  -– Has the message been processed
  );
```

The fields of interest to a developer of an action pack are:

* action - The name / identifier of the action to perform
* sender - Who or what sent the message
* activation - ACT on the message or SKIP it. Typically, ACT.
* payload - Any information that the action handler requires to handle the event. e.g. Number of passengers / Temperature of the coolant / Generating Capacity / Number of widgets per minute being produced or whatever.

Once a message had been process it would generally be marked as such so that it isn't processed twice for the same event. Optionally, the sender can also request an acknowledgement, ACK, be sent.