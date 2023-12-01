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

# Day 1, Part 2

Now, the value of a line is still a two-digit number, but instead of using only numeric characters, the first and last digits can also be written out, e.g.:

    oneskcm2
    2slkethree29
    eight0skm1s

have values 12, 29, and 81 for a total of 122. 'Zero', however, is invalid.

## Approach
**Assume:**  
Each line of input has at least one numeral _or_ written-out number. There are no upper-case characters.

**Initialize:**  

    sum = 0
    first_digit = None
    last_digit = None
    digit_str = ["one", "two", "three", "four", "five", "six", "seven", "eight", "nine"]
    line = ""

**Run:**  

    For each character c in input:
      If c is a newline:  
        sum += 10*first_digit + last_digit  
        first_digit = None  
        last_digit = None
        line = ""
      Else if c is numeric:
        last_digit = c
        If first_digit is None, first_digit = c
      Else:
        line += c
        If line contains e in digit_str:
          last_digit = e
          If first_digit is None, first_digit = e
        line = c