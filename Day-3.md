# Day 3, Part 1

The input file has three types of object; periods, which act as fillers; numbers; and 'symbols'. If a number is adjacent to a symbol vertically, horizontally, or diagonally, it is a part number. Return the sum of the part numbers.

## Assume

## Initialize

    sum = 0
    input_lines = vector of input file lines

## Approach

    For line in input_lines:
      (cc_s, cc_e) = 0
      while cc_e < len(max_cols):
        cc_s = index of first numeral in line after cc_e
        cc_e = index of first non-numeral in line after cc_s

        valid = False
        (min_r, max_r, min_c, max_c) = (max(0, rr - 1), min(len(input_lines), rr + 1), max(0, cc_s - 1), min(len(line), cc_e))
        
        if(non-digit or period is found in row above, row below, left/right chars)
          valid = True

        sum += valid*int(line[cc_s:cc_e])