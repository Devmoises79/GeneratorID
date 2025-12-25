# Python ID Generator

A simple demonstration of Python's `id()` function.

## Description
This project shows how Python assigns unique identifiers to objects in memory. The `id()` function returns the memory address of an object, which is unique for each object during its lifetime.

## Features
- Demonstrates Python's `id()` function
- Shows object identity in action
- Clean and simple code for learning

## How to Run
```bash
python id_generator.py
```

## Code Example
```python
# Create two string objects
first_value = "Value 1"
second_value = "Valor 2"

# Display their unique IDs
print("The first id is:", id(first_value))
print("The second id is:", id(second_value))
```

## Output Example
```
The first id is: 140245319321712
The second ID is: 140245319321840
```

## What You'll Learn
- How Python tracks objects in memory
- The difference between object identity and value
- Basics of Python's memory management

## Requirements
- Python 3.x

## License
MIT