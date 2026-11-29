# PDA-Postfix-Prefix
Compilation Technique Project

# Postfix and Prefix PDA

## 1. Project Description

This project implements a Pushdown Automaton (PDA) to recognize valid Postfix and Prefix expressions. The implementation is based on the formal definition and transition functions of each PDA, using Python.

## 2. Project Objectives

- Understand how a Pushdown Automaton works.
- Design PDA transitions for Postfix and Prefix expressions.
- Implement both PDA designs using Python.
- Test valid and invalid expressions to verify the implementation.

## 3. Formal Definition

Each PDA is defined using the following components:

- Q: Set of states
- Σ: Input alphabet
- Γ: Stack alphabet
- δ: Transition function
- q0: Initial state
- Z0: Initial stack symbol
- F: Set of final states

The detailed transition functions for Postfix and Prefix are explained in their respective program files.

## 4. Project Structure

text
PDA-Postfix-Prefix/
│
├── postfix/
│   └── postfix.ipynb
│
├── prefix/
│   └── prefix.ipynb
│
├── testing/
│   ├── postfix_testing/
│   └── prefix_testing/
│
└── README.md

## 5. Postfix PDA

The Postfix PDA processes operands before operators. It uses a stack to track the operands and checks whether the expression follows the correct Postfix structure.

The program uses states and transitions based on the Postfix PDA formal definition.

## 6. Prefix PDA

The Prefix PDA processes operators before their operands. It uses a stack to track the number of operands still required.

When an operator is read, the PDA adds two operand requirements to the stack. When an operand is read, one requirement is removed.

## 7. Testing Results

Both PDA implementations were tested using 11 test cases each, consisting of valid and invalid expressions.

| PDA | Total Test Cases | Passed | Failed |
|---|---:|---:|---:|
| Postfix | 11 | 11 | 0 |
| Prefix | 11 | 11 | 0 |
| **Total** | **22** | **22** | **0** |

All test cases produced the expected results. Valid expressions were accepted, while invalid expressions were rejected.

Testing screenshots and results are available in the `testing` folder.

## 8. Programming Language and Platform

- Programming Language: Python
- Platform: Google Colab
- Repository: GitHub

## 9. How to Run

1. Open the Postfix or Prefix notebook from this repository.
2. Open the notebook using Google Colab.
3. Run the code cells.
4. Enter an expression to check whether it is accepted or rejected by the PDA.

## 10. AI Usage

AI tools were used as supporting tools during the development process, including assistance with understanding PDA transitions, Python implementation, debugging, and code explanations.

The final implementation and testing results were reviewed by the group.
