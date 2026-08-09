# Smart-Traffic-Flow-Using-Reinforcement-Learning
Reinforcement Learning–based traffic signal control system that dynamically optimizes signal timings to reduce congestion and vehicle waiting time in a simulated intersection.

📌 Project Description

This project demonstrates how Reinforcement Learning (RL) can be used to optimize traffic signal control at an intersection.
Instead of using fixed-time traffic lights, an RL agent learns from traffic conditions and dynamically adjusts signal timings to improve traffic flow and reduce congestion.
The project is implemented as part of an academic Reinforcement Learning assignment, focusing on understanding RL concepts through a real-world inspired problem.

How RL concept is used :

The traffic signal controller is modeled as a Reinforcement Learning environment:

Agent:
The traffic signal controller

Environment:
Simulated traffic intersection with multiple lanes

State:

Number of vehicles waiting in each lane

Current traffic signal phase

Action:

Change the traffic light phase (e.g., Green for North-South or East-West)

Keep the current signal phase

Reward:

Negative reward for longer waiting times

Positive reward for smoother traffic flow

Learning Process:
The agent interacts with the environment, receives rewards, and gradually learns which signal decisions lead to better traffic flow.


Tools Used for Simulation:

Python for environment logic

NumPy for state updates and calculations

Custom simulation logic for:

Vehicle arrivals

Queue updates

Signal transitions

Google Colab used for running and visualizing simulations.

Tech Stack: Python , Numpy , Matplotlib (visualization of training results and performance metrics), Q-Learning? Deep Q-Learning algorithm (used to train the traffic signal controller to make optimal decisions).

## Architecture Diagram

Below is the responsive architecture diagram for the smart traffic flow optimization system using reinforcement learning:

![Architecture Diagram](architecture-diagram.svg)

The diagram highlights the main flow:
- Traffic simulation of vehicles, queues, and intersection states
- RL agent decision-making for phase changes
- Reward system based on waiting time and traffic flow
- Performance feedback loop for learning

