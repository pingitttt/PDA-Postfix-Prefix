# PDA-Postfix-Prefix
Compilation Technique Project

## 1. Project Description

This project is developed as part of the Compilation Technique course. It focuses on designing and implementing Pushdown Automata (PDA) to recognize valid and invalid expressions in Postfix and Prefix notation.

Both PDA programs are implemented using Python and executed through Google Colab.

## 2. Project Objectives

- Design a PDA for Postfix notation.
- Design a PDA for Prefix notation.
- Implement both PDA designs using Python.
- Test valid and invalid expressions.
- Display the transition process through step-by-step tables.

## 3. Formal Definition

Both PDA designs use the following components:

- States (Q): {q0, q1, q2}
- Input Alphabet (Σ): {a, +}
- Stack Alphabet (Γ): {A, Z0}
- Initial State: q0
- Initial Stack Symbol: Z0
- Final State (F): {q2}

The transition functions are different for Postfix and Prefix notation.

## 4. Project Structure

- postfix/: Contains the Postfix PDA implementation.
- prefix/: Contains the Prefix PDA implementation.
- testing/: Contains testing documentation and results.
- README.md: Contains project documentation.

## 5. Postfix PDA

The Postfix PDA processes operands before operators. The program uses a stack to keep track of the operands being processed. When it reads an operand, it updates the stack according to the defined transitions. When it reads an operator (+), it pops a symbol from the stack.

The expression is accepted when all input symbols have been processed and the automaton reaches the final state q2.

## 6. Prefix PDA

The Prefix PDA processes operators before their operands. The program uses the stack to track the number of operands that are still required. When it reads an operator (+), it adds a requirement to the stack. When it reads an operand (a), it removes a requirement from the stack.

The expression is accepted when all input symbols have been processed and the stack returns to its initial symbol Z0 before reaching q2.

## 7. Testing

Both PDA programs are tested using valid and invalid expressions. Each program includes test cases to check whether input strings are accepted or rejected based on the PDA transitions.

The final testing results will be updated after all test cases have been verified.

## 8. Programming Language and Platform

- Programming Language: Python
- Platform: Google Colab
- Repository: GitHub

## 9. How to Run

1. Open the Postfix or Prefix notebook from the repository.
2. Open the notebook using Google Colab.
3. Run the code cells in order.
4. Enter an expression to test the PDA.
5. Check the result to see whether the expression is accepted or rejected.

## 10. AI Usage

AI tools were used as supporting tools during the development process, including understanding PDA transitions, developing the Python implementation, and explaining parts of the code.

The prompts used during development are included in the AI Prompt Appendix.
