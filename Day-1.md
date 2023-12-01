# Day 1, Part 1

The value of each line of the input file is a two-digit number, where the first (tens) digit is the first numeral in the line and the second (ones) digit is the last numeral. Return the sum of the line values.

For example:

    a4kjf9  
    2ks32  
    cvme9mms

have values 49, 22, and 99, summing to 170.

## Approach
**Assume:**  
Each line of input has at least one numeral.

**Initialize:**  

    sum = 0
    first_digit = None
    last_digit = None

**Run:**  

    For each character c in input:  
      If c is a newline:  
        sum += 10*first_digit + last_digit  
        first_digit = None  
        last_digit = None  
      Else if c is numeric:
        last_digit = c
        If first_digit is None, first_digit = c
      sum += 10*first_digit + last_digit