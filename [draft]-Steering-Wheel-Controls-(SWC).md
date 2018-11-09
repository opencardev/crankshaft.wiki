Steering Wheel Controls are the buttons and / or dials located on, or close to, your steering wheel that allow you to keep your eyes on the road whilst interacting with your car's head unit. They are a great, simple safety feature as well as a convenience so naturally it is desirable to interact with Crankshaft using these controls.

Broadly speaking there's at least two common approaches to SWC interaction with your head unit:

- Resistance
- [Controller Area Network](https://en.m.wikipedia.org/wiki/CAN_bus) (CAN)

## Resistance

In the early years of SWC, it was common to use a single wire running from the steering wheel to the head unit. Each button would trigger a different level of resistance in the voltage sent down the wire to the head unit, allowing the head unit to act accordingly.

### Resistance SWC to Crankshaft inputs

Two common methods for translating SWC inputs into keystrokes for Crankshaft are:

1. a JoyCon adaptor
1. a DIY Arduino-based adaptor

#### JoyCon

The JoyCon adaptors are the more expensive, but easier option.

#### DIY Arduino

A DIY Arduino-based adaptor is a cheaper solution but is also more complex than a plug and play style solution such as a JoyCon adaptor.

## CAN

Current and recent generation vehicles use the Controller Area Network protocol to manage interaction between components.