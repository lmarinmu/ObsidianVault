
2025-04-23 15:03

Status: #finished

Tags: #AI #tech 


# AI introduction and Agents



![[Pasted image 20250423150351.png]]
1. Environment  
    
- Everything external to the agent.    
- It produces percepts (inputs) which the agent receives through sensors.   
- It also receives actions (outputs) from the agent through actuators.  

2. Agent  
    
- The entity that perceives its environment and acts upon it.  
- It could be a human, robot, thermostat, or a software bot (softbot).  
    
3. Sensors  

- Devices or mechanisms through which the agent gathers information (percepts) from the environment.  
    
4. Actuators  ...

>[!note]
>environment is what gives the inputs and receives the outputs

- Components through which the agent affects the environment (e.g., motors, limbs, speech synthesis).
![[Pasted image 20250423150729.png]]

**Environment**: The game world including (the maze, the food, ghosts walls, power ups) 
**Sensors**: position of nearby ghosts, position of dots and walls, etc.
**Precepts**: (information received from the sensors) ex: there's a ghost 2 tiles ahead

### ✅ **How it all fits**

- The **environment** (the maze and its contents) provides **percepts** through **sensors**.
- Pac-Man’s agent processes those percepts to decide on an **action** (e.g., turn left to avoid a ghost).
- The **actuators** carry out that action in the game world.


we are talking about rational agents, basically a rational agent tries to maximize the expected value of a performance measure, by choosing to to do whichever actions or in what way to accomplish this task
![[Pasted image 20250423151038.png]]

Task environment in this case  refers to the attributes or parameters need to create a rational agent with a specified task `I GUESS`

>[!important]
>Example of the task environment of a rational agent

![[Pasted image 20250423151620.png|620]]
![[Pasted image 20250423152404.png|600]]

This chart is about **types of environments** in which intelligent agents operate. It compares different environments


![[Pasted image 20250423152540.png|600]]

### 🚨 Key Takeaway

> **"The environment type largely determines the agent design."**

If the environment is unpredictable or partially observable, the agent must handle uncertainty, plan ahead, and sometimes even learn from experience (e.g., using reinforcement learning).

## **Types of Agents**

1. **Simple reflex agents**
2. **Reflex agents with state**
3. **Goal-based agents**
4. **Utility-based agents**
![[Pasted image 20250423153502.png]]

### 1. **Simple Reflex Agents**

- **How they work**: React **only** to the **current percept** using condition-action rules ("if... then...").
    
- **No memory** or consideration of history.
    
- ✅ **Fast**, but ❌ **can't handle partial observability or change over time** . `WHY?`
    

> **Example**: A thermostat:
> 
> - If temperature < 20°C → turn heater ON
>     
> - If temperature ≥ 20°C → turn heater OFF
>

![[Pasted image 20250423153847.png|625]]

### 2. **Reflex Agents with State**

- **How they work**: Use **internal state** to remember part of the percept history.
    
- This helps deal with **partially observable** environments.  `WHY?`
    

> **Example**: A cleaning robot:
> 
> - If it remembers it just cleaned a spot → move on
>     
> - If it detects dirt → clean it
>     
> - Tracks what rooms it has visited

![[Pasted image 20250423154305.png|625]]

### 3. **Goal-based Agents**

- **How they work**: Act to **achieve specific goals**, not just react.
    
- They evaluate **possible actions** and choose those that **lead to the goal**.
    

> **Example**: A chess-playing agent:
> 
> - Goal: checkmate opponent
>     
> - It simulates future moves to decide the best one to reach the goal
>

>[!important]
>They don't have a premade set of actions mapped to a set of inputs, the can evaluate the situation, simulate and finde the optimal action to achieve the goal

![[Pasted image 20250423154843.png]]

### 4. **Utility-based Agents**

- **How they work**: Choose actions based on a **utility function** — a measure of **desirability** (not just achieving goals).
    
- Handle **trade-offs and uncertainty** better than goal-based agents.
    

> **Example**: A self-driving car:
> 
> - Goal: reach destination
>     
> - Utility: maximize safety, minimize time and fuel use
>     
> - Chooses the route with the **best balance of these factors**
>

| Feature                     | **Goal-Based Agents**                            | **Utility-Based Agents**                                                  |
| --------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------- |
| **Decision Criteria**       | Choose actions that **achieve a goal**           | Choose actions that **maximize utility (desirability)**                   |
| **Can Handle Trade-offs?**  | ❌ No — only cares if the goal is achieved or not | ✅ Yes — evaluates how **good** or **bad** different outcomes are          |
| **Flexibility**             | Less flexible: only checks if goal is met        | More flexible: can rank and compare different outcomes                    |
| **Example of Evaluation**   | "Did I reach my destination?"                    | "How safe, fast, and comfortable was my trip?"                            |
| **Handling Multiple Goals** | Difficult — must switch or prioritize manually   | Easier — can assign utilities to each goal and combine them               |
| **Uncertainty Support**     | Limited — binary success/failure                 | Strong — can weigh probabilities and expected outcomes                    |
| **Example**                 | A robot with the goal: "Pick up the box"         | A robot that prefers picking up the **lightest** or **closest** box first |
| **Analogy**                 | Reaching a finish line                           | Choosing the **best** route to the finish line                            |
|                             |                                                  |                                                                           |

---

### **FINALLY**

![[Pasted image 20250423155414.png|625]]

> This is more complicated will have to look later, don't have time
# References

https://aima.eecs.berkeley.edu/slides-pdf/chapter02.pdf
https://ai.berkeley.edu/lecture_slides.html