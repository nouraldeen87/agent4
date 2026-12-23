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

## Tool 01

### Prompt used

Create a Python script named `tool_01.py` based on the provided `tool_template.py`.

The script must act as a Python Code Explainer. It should allow users to paste multiline Python code, ask an optional question, and select their programming level.

Use the Groq API to analyze the submitted code and explain it in clear Arabic.

The explanation must include:
- A short overview of the program.
- A step-by-step explanation of important lines.
- Explanations of variables, functions, loops, and conditions.
- The expected output.
- Potential errors and common misunderstandings.
- A practical example and learning tip.

Preserve the template's `.env` loading, API key validation, Groq API integration, error handling, and Dashboard injection mechanism.

Do not execute the submitted code or claim that it was executed. Do not invent program behavior or expected output.

Display the explanation in the terminal and inject the code and explanation into the Dashboard using the `TOOL_01_OUTPUT` markers.

Return the complete runnable Python script.

### Development and testing

The generated tool was reviewed and tested with a simple Python `for` loop using `range(3)`.

The tool successfully:
- Accepted multiline Python code.
- Generated a clear Arabic explanation.
- Explained the loop, variable, and expected output.
- Identified potential mistakes and provided a learning example.
- Displayed the result in the terminal.
- Successfully injected the result into the Dashboard.

The generated code was reviewed for syntax and its main implementation components.

### Iterations and fixes

It took 3 iterations. While testing, I did not fully understand how `range` was
explained, so I asked: "I don't get the range method explain it". While
reviewing the output, I also found that it wrongly limited the loop variable to
the inside of the loop, so I added a rule about Python scope to the system
prompt.

### Improvements

The generated tool includes additional features beyond the basic template:
- Python syntax checking using `ast.parse()` without executing the submitted code.
- Optional student questions and programming-level selection.
- Arabic terminal support.
- HTML escaping for safer Dashboard output.
- More detailed error handling and a larger response-token limit.

### Reflection

This tool helps me understand Python code instead of simply copying solutions.
Its step-by-step Arabic explanation shows me how the output is produced and
where I could make mistakes.

## Dashboard

### Prompt used
Generate a complete dashboard/index.html and a separate style.css for my personal toolkit.
Show my name (Nour Eddin) and the tagline "Two small agents that explain the code and documents I need to understand."
Add two tool cards side by side, stacked on mobile: "Python Code Explainer" and "PDF Summarizer", each with a short description and a scrollable output area that supports Arabic (dir="auto") and shows formatted HTML output.
In the Tool 01 card add <!-- TOOL_01_OUTPUT_START --> and <!-- TOOL_01_OUTPUT_END --> where the output should appear. Do the same in Tool 02 with TOOL_02_OUTPUT_START and TOOL_02_OUTPUT_END.
Below, list my six SKILLS files (journalist, HR, communications, sales, task_01, task_02), each with a one-line description.
Style: clean and calm, teal accent, light and dark mode, system fonts, no external libraries.

### Final reflection
This week I built AI workflows for a journalist, an HR recruiter, a communications officer and a sales representative, then two tools for myself. My own tools explain Python code in Arabic and summarize PDF files. What surprised me was how strongly the wording of a prompt changes the quality of the result. I learned that a script which reads input, calls an AI with clear rules and acts on the answer is a simple agent. I plan to use these tools while studying new code and long documents. I will keep improving their instructions when an output is not useful.
