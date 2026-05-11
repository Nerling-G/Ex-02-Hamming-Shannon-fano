# Ex: 02 - Huffman - Shannon_fano
## AIM:
Consider a discrete memoryless source with symbols and statistics {0.125, 0.0625, 0.25, 0.0625, 0.125, 0.125, 0.25} for its output. Apply the Huffman and Shannon-Fano to this source. Show that draw the tree diagram, the average codeword length, Entropy, Variance, Redundancy, Efficiency.

## TOOLS REQUIRED:
Python IDE with Numpy and Scipy.

## PROGRAM:

```
import numpy as np
import math

p = []
lengths_list = [] # Renamed from 1k
L = 0 # Initialize L
hs = 0 # Initialize hs

n = int(input("Enter the number of Samples: "))

for i in range (n):
    pr = float(input(f"Enter the probability of sample values {i + 1}: "))
    p.append(pr)

for j in range (n):
    current_length = float(input(f"Enter the length of the sample values {j + 1}: ")) # Renamed from 1
    lengths_list.append(current_length)

# Avg length of the code word

for k in range (n):
    Avg1 = p[k] * lengths_list[k]
    L = L + Avg1

# Entropy

for k in range (n):
    e = p[k] * math.log(1 / p[k], 2)
    hs = hs + e

hs = round(hs,3)

# Efficiency

eff = hs / L
eff = round(eff,3)

# Redundancy

red = round(1 - eff, 3)

# Variance

var = 0

for k in range(n):
    var1 = p[k] * (lengths_list[k]-L)**2
    var = var + var1

var = round(var, 3)

print(f"Average Codeword Length is: {L}")
print(f"Entropy is : {hs}")
print(f"Efficiency is : {eff}")
print(f"Redudancy is: {red}")
print(f"Variance is: {var}")
```


## CALCULATION:

## OUTPUT:

<img width="797" height="365" alt="image" src="https://github.com/user-attachments/assets/7c2fd311-2ad4-40fb-8030-4e9806a4d15a" />



## RESULT:
The Huffman and Shannon-Fano of the given statistics {} using python are verified.
