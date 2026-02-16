# Exercise 1: Logic Puzzle with Explanation
### Objective: Guide the model to solve a problem with explicit reasoning.

## Write a logic puzzle (e.g., "Alice is older than Bob, Bob is older than Carol. Who is the youngest?").
Carol is the youngest.

This is a simple case of transitive logic: if  and , then .

The hierarchy is:
1. Alice (Oldest)
2. Bob
3. Carol (Youngest)


## Prompt the model: "Explain your reasoning before giving the final answer."
Gemini said
To find the youngest person, we can break this down into a simple logical hierarchy:

1. Analyze the first comparison: "Alice is older than Bob." This tells us that Bob is younger than Alice (Alice>Bob).

2. Analyze the second comparison: "Bob is older than Carol." This tells us that Carol is younger than Bob (Bob>Carol).

3. Combine the relationships: Since Alice is older than Bob, and Bob is older than Carol, the descending order of age is Alice → Bob → Carol.

Final Answer:
Carol is the youngest.


## Verify that the model provides step-by-step reasoning followed by the correct answer.
Final Answer:
Carol is the youngest.
