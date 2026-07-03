# Evaluate Reverse Polish Notation (RPN) - Java

## Problem Statement

You are given an array of strings called `tokens`.

Each token is either:
- A number
- An operator (`+`, `-`, `*`, `/`)

The expression is written in **Reverse Polish Notation (Postfix Expression)**.

Return the value of the expression.

---

## Example 1

```text
Input:
["2","1","+","3","*"]

Output:
9
```

Explanation:

```
2 1 + 3 *

↓

(2 + 1)

↓

3 3 *

↓

3 * 3

↓

9
```

---

## Example 2

```text
Input:
["4","13","5","/","+"]

Output:
6
```

Explanation:

```
13 / 5 = 2

4 + 2 = 6
```

---

# What is the interviewer asking?

The interviewer wants you to evaluate a mathematical expression written in **Postfix (Reverse Polish) Notation**.

Unlike normal expressions:

```
(2 + 1) * 3
```

Postfix notation is written as

```
2 1 + 3 *
```

Notice that the operator comes **after** the operands.

Instead of

```
A + B
```

it becomes

```
A B +
```

---

# Why Reverse Polish Notation?

Normally we need parentheses.

Example

```
((2+1)*3)
```

But postfix expressions don't need parentheses because the order of evaluation is already determined.

This is why calculators and compilers often use postfix notation internally.

---

# How to think about the problem

Read the expression from **left to right**.

Whenever you see

- a **number** → store it
- an **operator** → use the last two stored numbers

This naturally leads to using a **Stack**.

---

# Why Stack?

A stack follows **LIFO (Last In First Out)**.

Whenever an operator appears, it always uses the **last two operands**.

That is exactly what a stack provides.

---

# Mental Model

Always remember this rule:

```
Number  -> Push

Operator -> Pop two numbers
          -> Calculate
          -> Push result
```

Continue until the entire array is processed.

The last remaining value in the stack is the answer.

---

# Dry Run

Input

```
["2","1","+","3","*"]
```

Initially

```
Stack = []
```

Read "2"

```
Push 2

Stack

[2]
```

Read "1"

```
Push 1

Stack

[2,1]
```

Read "+"

```
Pop 1
Pop 2

2 + 1 = 3

Push 3

Stack

[3]
```

Read "3"

```
Push 3

Stack

[3,3]
```

Read "*"

```
Pop 3
Pop 3

3 * 3 = 9

Push 9

Stack

[9]
```

Answer

```
9
```

---

# Why subtraction and division need special handling?

Suppose stack contains

```
10
5
```

Top is

```
5
```

Below it is

```
10
```

Correct subtraction is

```
10 - 5
```

NOT

```
5 - 10
```

Therefore

```java
int second = stack.pop();
int first = stack.pop();

stack.push(first - second);
```

Same for division.

---

# What does this problem teach?

This problem teaches

- Stack
- LIFO
- Expression Evaluation
- Parsing
- Simulation
- Intermediate Result Handling

This is one of the most important Stack interview questions.

---

# How to identify this problem?

Whenever the question contains words like

- Reverse Polish Notation
- Postfix Expression
- Evaluate Expression
- Arithmetic Expression
- Stack Calculator

Immediately think

```
Use Stack
```

---

# How interviewers ask this question?

They may ask

> Evaluate Reverse Polish Notation.

or

> Evaluate a postfix expression.

or

> Build a postfix calculator.

or

> Evaluate an expression where operators come after operands.

---

# Brute Force Approach

Instead of using a stack,

Repeatedly scan the expression.

Whenever you find an operator,

1. Take the previous two operands.
2. Calculate the answer.
3. Replace those three tokens with the result.
4. Start scanning again.
5. Repeat until only one element remains.

---

## Example

```
2 1 + 3 *

↓

3 3 *

↓

9
```

---

## Why do we need a while loop?

Initially

```
2 1 + 3 *

Size = 5
```

Condition

```java
while(list.size() > 1)
```

is

```
5 > 1
```

True.

---

### First iteration

Find

```
+
```

Calculate

```
2 + 1 = 3
```

Replace

```
2 1 +
```

with

```
3
```

Now

```
3 3 *

Size = 3
```

Again

```
3 > 1
```

True.

---

### Second iteration

Find

```
*
```

Calculate

```
3 * 3 = 9
```

Replace

```
9

Size = 1
```

Now

```
1 > 1
```

False.

Loop stops.

---

## Why not just use a for loop?

The `for` loop only performs **one replacement**.

Example

```
2 1 + 3 *

↓

3 3 *
```

The expression is still not completely evaluated.

The `while` loop keeps simplifying the expression until only one value remains.

Think of it like

```
while(expression is not completely solved)

       scan

       find operator

       evaluate

       replace

repeat
```

---

## Brute Force Java Solution

```java
import java.util.*;

class Solution {

    public int evalRPN(String[] tokens) {

        List<String> list = new ArrayList<>(Arrays.asList(tokens));

        while (list.size() > 1) {

            for (int i = 0; i < list.size(); i++) {

                String token = list.get(i);

                if (isOperator(token)) {

                    int a = Integer.parseInt(list.get(i - 2));
                    int b = Integer.parseInt(list.get(i - 1));

                    int result = 0;

                    switch (token) {

                        case "+":
                            result = a + b;
                            break;

                        case "-":
                            result = a - b;
                            break;

                        case "*":
                            result = a * b;
                            break;

                        case "/":
                            result = a / b;
                            break;
                    }

                    list.remove(i);
                    list.remove(i - 1);
                    list.remove(i - 2);

                    list.add(i - 2, String.valueOf(result));

                    break;
                }
            }
        }

        return Integer.parseInt(list.get(0));
    }

    private boolean isOperator(String s) {

        return s.equals("+") ||
               s.equals("-") ||
               s.equals("*") ||
               s.equals("/");
    }
}
```

---

# Brute Force Complexity

Time Complexity

```
O(n²)
```

Reason

- Every iteration scans the array.
- Removing elements shifts remaining elements.
- Multiple scans are required.

Space Complexity

```
O(n)
```

---

# Optimal Approach (Stack)

Algorithm

```
for every token

    if number

        push

    else

        pop second operand

        pop first operand

        calculate

        push result

return stack.pop()
```

---

# Dry Run

Input

```
["4","13","5","/","+"]
```

Stack

```
[]
```

Read

```
4
```

```
[4]
```

Read

```
13
```

```
[4,13]
```

Read

```
5
```

```
[4,13,5]
```

Read

```
/
```

Pop

```
5
13
```

Calculate

```
13 / 5 = 2
```

Push

```
[4,2]
```

Read

```
+
```

Pop

```
2
4
```

Calculate

```
4 + 2 = 6
```

Push

```
[6]
```

Answer

```
6
```

---

# Optimal Java Solution

```java
import java.util.Stack;

class Solution {

    public int evalRPN(String[] tokens) {

        Stack<Integer> stack = new Stack<>();

        for (String token : tokens) {

            switch (token) {

                case "+":
                    stack.push(stack.pop() + stack.pop());
                    break;

                case "-":

                    int second = stack.pop();
                    int first = stack.pop();

                    stack.push(first - second);
                    break;

                case "*":

                    stack.push(stack.pop() * stack.pop());
                    break;

                case "/":

                    int divisor = stack.pop();
                    int dividend = stack.pop();

                    stack.push(dividend / divisor);
                    break;

                default:

                    stack.push(Integer.parseInt(token));
            }
        }

        return stack.pop();
    }
}
```

---

# Optimal Complexity

Time Complexity

```
O(n)
```

Every token is processed exactly once.

Space Complexity

```
O(n)
```

In the worst case, all numbers are stored in the stack.

---

# Interview Explanation (Best Answer)

"I iterate through the tokens one by one.

- If the current token is a number, I push it onto the stack.
- If it is an operator, I pop the top two operands, perform the operation, and push the result back.

The stack always stores intermediate results.

After processing all tokens, only one value remains in the stack, which is the final answer."

---

# Key Takeaways

| Topic | Explanation |
|-------|-------------|
| Data Structure | Stack |
| Pattern | Simulation |
| Main Idea | Push numbers, pop on operators |
| Brute Force | Repeatedly replace operand operand operator |
| Optimal | Single pass using Stack |
| Brute Force Time | O(n²) |
| Optimal Time | O(n) |
| Space Complexity | O(n) |
| Interview Pattern | Stack + Expression Evaluation |

---

# One-Line Rule to Remember

```
Number → Push

Operator → Pop two values → Calculate → Push result

End of traversal → Stack contains exactly one value → Answer
```
