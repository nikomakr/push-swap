# Push-Swap

A Go implementation of a non-comparative sorting algorithm using two stacks and a limited instruction set.

---

## Overview

Push-Swap is a project that sorts a list of integers using two stacks — **stack a** and **stack b** — and a defined set of operations. The goal is to sort stack a in ascending order (smallest at the top) using the fewest possible instructions.

The project consists of two programs:

- **`push-swap`** — calculates and outputs the smallest list of instructions to sort the given integers.
- **`checker`** — reads a list of instructions from standard input, executes them, and verifies whether the result is correctly sorted.

---

## Instructions

| Instruction | Description |
|-------------|-------------|
| `pa` | Push the top element of stack b onto stack a |
| `pb` | Push the top element of stack a onto stack b |
| `sa` | Swap the first two elements of stack a |
| `sb` | Swap the first two elements of stack b |
| `ss` | Execute `sa` and `sb` simultaneously |
| `ra` | Rotate stack a upward (first element becomes last) |
| `rb` | Rotate stack b upward |
| `rr` | Execute `ra` and `rb` simultaneously |
| `rra` | Reverse rotate stack a (last element becomes first) |
| `rrb` | Reverse rotate stack b |
| `rrr` | Execute `rra` and `rrb` simultaneously |

---

## Usage

### push-swap

```bash
./push-swap "2 1 3 6 5 8"
```

Outputs a newline-separated list of instructions to sort the stack.

### checker

```bash
echo -e "rra\npb\nsa\nrra\npa" | ./checker "3 2 1 0"
```

Outputs `OK` if the instructions correctly sort stack a and leave stack b empty, or `KO` otherwise.

### Combined

```bash
ARG="4 67 3 87 23"; ./push-swap "$ARG" | ./checker "$ARG"
```

---

## Error Handling

Both programs display `Error` on standard error in the following cases:

- An argument is not a valid integer
- Duplicate values are provided
- `checker` receives an unrecognised or incorrectly formatted instruction

---

## Example

Given the initial stack `2 1 3 6 8 5`, the following sequence sorts it:

```
sa      → swap 1 and 2
pb pb pb → move 3, 2, 1 to stack b
rb      → rotate stack b
rrr     → reverse rotate both stacks
pa pa pa → push all back to stack a
```

Result: `1 2 3 5 6 8` ✓

---

## Requirements

- Written in **Go**
- Only standard Go packages are permitted
- Unit tests are recommended