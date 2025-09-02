
2025-04-25 11:42

Status:

Tags: #AI #tech 

# Uninformed Search

well talk about
	**Agents that plan ahead**
	**Search Problems**
	**Uninformed search Methods** (Depth first search) (Breadth first search) (Uniform cost search)

## **Agents that Plan**

![[Pasted image 20250425115056.png|450]]

**Can  a reflex agent be rational**:
A reflex agent **can be rational**, but **only if the environment is simple and predictable enough** that reflexes alone lead to the best outcome.

**For example**
With a simple enough maze a reflex agent(pac-man) with no memory and a sensory range of 1 tile ahead, can be rational (try to optimize to get the best outcome) by choosing the most obvious move

![[Pasted image 20250425122831.png]]

However the opposite is the most likely, due to the limitation it doesn't try to or make   the most optimal decision (stays in place)

![[Pasted image 20250425122932.png]]


![[Pasted image 20250425123753.png]]

then we compare optimal vs complete planning, and observe that complete planning or planning the whole scenario before moving is more optimal, as is logical

## **Search Problems**

![[Pasted image 20250425124423.png]]
- **State Space**: all the possible situations the agent can be in
- **Successor Function**: Describes how the agent can move from one state to another
	- Actions
	- Costs
- **Start State and Goal Test**


> The agent explores possible states using actions, guided by the successor function, until it finds a **path (solution)** from the **start state** to a **goal state**.

![[Pasted image 20250425130439.png]]

![[Pasted image 20250425130534.png]]

here we can se the world states but depending on the task the search world will be smaller

![[Pasted image 20250425130747.png]]

### **Thought process**

Search space:
- Dots eaten or not 
- Player position
- Ghost position (if they are permanently scared won't matter)
- does the position of each dot matter?, since it doesn't change between states, but i figure is still important information to have, or in the movement graph (would the state space graph be the same, because the state space graph evolves when a player moves(only if ghost don't matter))


>Then we talk about DFS BFS, cost-Sensitive search (UFS)

![[Pasted image 20250807171124.png]]
# 

guesses
6913

1234     2 fijas  *9876*  2pikas
1267      2fijas   7894  1pika
9265     1pk1fija 7624  1pik
1862     2fija      1753   1fija1pika
1964     3fijas   1589  2pikas



random guesses, then look for numbers that are and come from them, but still doest make much sense though

say differente numbers eacht time, to get all the,i would have at most 3 gropus

4823  
6789   1pika     1234 2pikas
7890   1fija        5678 2pika
8901  1pika        9012 0pikas
2394  3pikas     3456  3pikas
9230  2pikas      4387  2fijas 1pika
2834   4pikas     4 5   8 3
3248 1

0953
0987 1fija     1234  1pika
6584 2f 1p    5678  1pika
6538  2p 1f   9123   2pikas
5284  1f 1p    1950  3pikas
1586 pin   



650

328 0       456 1pk
145 1pk    573 2pk
167 1pk     385 2fijas
910 1pk    219 1pika
741 0          295 2fijas
659 2fijas   395




que tanto vale comvertir una pika a una fija, vale la pena perder un slot de aprendizaje?





