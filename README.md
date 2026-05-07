# Heredity - Genetic Probability Calculator

A Bayesian inference program that calculates gene and trait inheritance probabilities in family trees using probabilistic modeling.

## Overview

This project uses conditional probability to determine:
- **Gene distribution**: The probability that each person has 0, 1, or 2 copies of a particular gene
- **Trait distribution**: The probability that each person expresses a trait based on their gene count

Given a family pedigree and observed traits, the program computes posterior probabilities by considering all possible genetic configurations consistent with the observed evidence.

## How It Works

The algorithm:
1. Loads family data from a CSV file (names, parent relationships, observed traits)
2. Generates all possible combinations of gene distributions across the family
3. Calculates joint probabilities for each configuration using:
   - Gene inheritance patterns from parents
   - Mutation probability (0.01)
   - Trait expression probabilities based on gene count
4. Filters configurations inconsistent with observed data
5. Normalizes probabilities to sum to 1

## Usage

```bash
python heredity.py <data.csv>
```

### Input CSV Format

The data file should contain columns:
- `name`: Person's name
- `mother`: Mother's name (blank if unknown)
- `father`: Father's name (blank if unknown)
- `trait`: 1 if person has trait, 0 if not, blank if unknown

Example:
```
name,mother,father,trait
Harry,Lily,James,
Lily,Anne,Henry,1
James,Chester,Grace,0
```

### Output

For each person, displays:
- **Gene**: Probability of having 0, 1, or 2 copies of the gene
- **Trait**: Probability of expressing the trait

## Sample Data

The `data/` directory includes three example family datasets:
- `family0.csv`: Simple family structure
- `family1.csv`: Larger family tree
- `family2.csv`: Family with partial information

## Technical Details

- **Language**: Python 3
- **Dependencies**: None (uses only standard library)
- **Key algorithms**: Bayesian inference, power sets for combinatorial enumeration

## Files

- `heredity.py`: Main program implementation
- `data/`: Sample family datasets in CSV format
