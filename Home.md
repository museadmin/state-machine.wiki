# Welcome to the state-machine wiki!

# Introduction

The state-machine Gem is a general purpose state machine implemented in such a way as to be easily extensible by the addition of "Action Packs" that tailor it to handle different requirements.

The intention is to provide a mechanism for linking together – and handling events in – widely different systems / applications. It is intended in a way to provide the same function as the brain. Not that it is another AI project, but in the sense that it links together a wide variety of sensory inputs and uses a common messaging framework to implement event handling for them.

[[https://github.com/museadmin/state-machine/blob/master/lib/state/wiki/img/human_senses.png|alt=brain]]

The senses are sensed via transducers and converted into messages – nerve impulses – by custom hardware. E.g

## The Ear:

An array of hairs of different lengths and so vibrate at given frequencies, are connected to nerves. The frequency is heard, and the nerve attached to that hair fires an impulse that is routed to the part of the brain that handles sound.

## Touch:

Somatosensory system converts pressure, vibration, heat, pain etc. into the same kind of nerve impulses.

Whether or not a given impulse is perceived as sound or touch is decided by the routing mechanism that ensures that a sound impulse is received by the parts of the brain that process sound, while touch is routed to the section of the brain that deals with that specific sensory input. E.g it came form a finger tip or a toe.

Synesthesia: It is hypothesised that we are all born able to taste sounds and hear smells etc. because we have random wiring in our brain that atrophies over time. Leaving us with an ‘agreed’ set of senses.

# The Action Hub - Borrowing from the nervous system

* The Action Hub is not AI
* It sits at the center of a network of incoming signals that all share the same format, just like the brain does at the center of the nervous system.
* The Hub is designed to provide a single event handler for widely differing – or not – inputs.
* The Hub is generic, with its functionality being extended by the addition of “Action Packs” that follow the same simple design. 
