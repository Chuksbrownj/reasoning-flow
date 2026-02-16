# Exercise 2: Step-by-Step Reasoning Prompt
### Objective: Use structured prompting to encourage reasoning.

## Choose a math or coding problem (e.g., "Calculate the factorial of 5").
Factorial means multiplying a number by all positive integers below it down to 1:

[
5! = 5 × 4 × 3 × 2 × 1
]

So, 5! = 120.


## Prompt the model: "Let's think step by step before answering."
### Step 1: Understand factorial
Factorial means multiplying a number by all positive integers below it down to 1.

[
n! = n × (n-1) × (n-2) × ... × 1
]

### Step 2: Apply it to 5

[
5! = 5 × 4 × 3 × 2 × 1
]

### Step 3: Multiply in order

* 5 × 4 = 20
* 20 × 3 = 60
* 60 × 2 = 120
* 120 × 1 = 120

### Final Answer:

[
\boxed{5! = 120}
]


## Compare outputs with and without the reasoning instruction.
First output was a straight calculation and answer while the secound one was more explanatory. 
