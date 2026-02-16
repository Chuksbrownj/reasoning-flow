# Exercise 3: Multi-Step Question Answering
### Objective: Break complex questions into smaller steps.

## Select a multi-step question (e.g., "What is 25% of the sum of 40 and 60?").
First, add 40 and 60 to get 100.
Then take 25% (which is one-quarter) of 100.

So, the final answer is 25.


## Create a prompt that asks the model to:

### 1️⃣ Restate the Problem

We need to find **25% of the sum of 40 and 60**.

---

### 2️⃣ Break It Into Smaller Steps

* **Step A:** Find the sum of 40 and 60.
* **Step B:** Find 25% of that result.

---

### 3️⃣ Solve Each Step

**Step A: Add 40 and 60**

[
40 + 60 = 100
]

**Step B: Find 25% of 100**

25% means:

[
\frac{25}{100}
]

So:

[
\frac{25}{100} \times 100 = 25
]

---

### ✅ Final Answer:

[
\boxed{25}
]


## Review the reasoning process and check the accuracy of the final solution.
First output was a straight calculation and answer while the secound one was more explanatory. 
