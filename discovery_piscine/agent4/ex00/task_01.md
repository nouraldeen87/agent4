# Task 01 --- Python Code Explainer

## Task name

Python Code Explainer

## Context

I use this tool when I study Python and find code that I do not fully
understand. I want to understand how the code works so I can learn
programming concepts instead of simply copying a solution.

## Input

-   Python source code pasted or typed by the user.
-   Optional: a specific question about the code or a line the user
    finds confusing.
-   Optional: the user's experience level (beginner, intermediate, or
    advanced).

## Expected output

The tool must respond in Arabic, in a clear and friendly teaching tone, and
provide:

1. A short summary of what the complete program does.
2. A step-by-step explanation of the code, following its original order.
3. Explanations of important variables, functions, conditions, loops, and
   other Python concepts used.
4. The expected output, when it can be determined from the code, with an
   explanation of how it is produced.
5. Likely errors or confusing parts, when relevant.
6. A small example or learning tip when it helps clarify a concept.

The explanation should use clear headings, simple language, and correctly
formatted code snippets. Keep it under 600 words for short snippets.

## Constraints

-   Explain the supplied code; do not silently rewrite it or replace it
    with a different solution.
-   Do not skip important lines. Group related lines only when that
    makes the explanation clearer.
-   Explain technical terms in simple Arabic and keep Python keywords
    and identifiers unchanged.
-   Do not claim that code was executed or tested unless it actually
    was.
-   If the code is incomplete or ambiguous, identify what is missing
    instead of inventing behavior.
-   If the code contains a possible bug, explain why it may be a bug and
    distinguish this from the code's intended behavior.
-   Keep the explanation appropriate to the experience level provided by
    the user. If no level is given, assume beginner to intermediate.

## Example

**Input:**

``` python
for number in range(3):
    print(number)
```

**Ideal output (shortened):**

هذا البرنامج يستخدم حلقة `for` لتكرار أمر الطباعة ثلاث مرات.

- `range(3)` ينتج الأرقام 0 و1 و2.
- في كل دورة تُخزَّن القيمة الحالية في المتغير `number`.
- `print(number)` تطبع قيمة المتغير.

الناتج المتوقع:

``` text
0
1
2
```
