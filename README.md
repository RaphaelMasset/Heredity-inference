# Heredity-inference

A probabilistic reasoning program that models genetic inheritance and trait expression.  
Given family data (parents, children, known traits), the program uses **Bayesian inference** to compute probabilities of individuals having 0, 1, or 2 copies of a gene and whether they express a trait.

## Overview
- Represents genetic transmission with mutation probability.  
- Enumerates all possible gene/trait distributions consistent with family data.  
- Computes **joint probabilities** across the network.  
- Updates and normalizes probability distributions for each person.  
- Demonstrates applications of **Bayesian networks** and **probabilistic inference**.

## Usage

### Windows
```
py heredity.py data.csv
```

### macOS/Linux
```
python3 heredity.py data.csv
```

## Input Format
The CSV must contain:
- \`name\` (string)  
- \`mother\` (string, blank if none)  
- \`father\` (string, blank if none)  
- \`trait\` (0 = does not have trait, 1 = has trait, blank = unknown)  

## Example Input
```
name,mother,father,trait
Harry,,,0
James,,,0
Lily,,,1
```

## Example Output
```
Harry:
  Gene:
    2: 0.0000
    1: 0.0000
    0: 1.0000
  Trait:
    True: 0.0000
    False: 1.0000
James:
  Gene:
    2: 0.0100
    1: 0.0300
    0: 0.9600
  Trait:
    True: 0.0188
    False: 0.9812
Lily:
  Gene:
    2: 0.0100
    1: 0.0300
    0: 0.9600
  Trait:
    True: 0.6536
    False: 0.3464
```

## Dependencies
- Python 3.8+  
- No external libraries required.
