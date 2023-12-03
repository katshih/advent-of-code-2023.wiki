# Day 2, Part 1
Each line of the input file ('game') contains several examples of samples with replacement from a bag of mixed red, blue, and green cubes. Given a maximum number of red, green, and blue cubes, which games were possible? Return the sum of the ID numbers of the games.

Input example:

    Game 1: 4 blue, 1 green; 12 red, 3 green, 9 blue
    Game 2: 3 red, 1 green, 3 blue; 15 green, 2 red, 8 blue; 2 blue, 3 red
    Game 3: 2 red, 12 blue, 3 green
    Game 4: 20 green; 3 blue, 3 red, 3 green

If there are maximum 12 red cubes, 13 green cubes, and 14 blue cubes, games 1 and 3 are possible, so the result should be 4.

## Approach
**Assume:**

Input is well-formatted.

**Initialize:**

    sum = 0
    id = 1
    max_map = {'r': 12, 'g': 13, 'b': 14}

**Run:**

    For line l in input:
      valid = 1
      pos = index of first ' ' after ':'
      while pos < length(l):
        pos_end = index of first ' ' after pos
        num = int(l[pos + 1:pos_end])
        type = l[pos_end + 1]

        if(num > max_map[type]):
          valid = 0
          break

        pos = index of first ' ' after pos_end
      sum += valid*id
      id += 1

# Day 2, Part 2
This time, for each game, we want to find the minimum number of each color cube to make the game possible and multiply them together. The answer is the sum of all the multiplied values, e.g. for the same inputs:

    Game 1: 4 blue, 1 green; 12 red, 3 green, 9 blue
    Game 2: 3 red, 1 green, 3 blue; 15 green, 2 red, 8 blue; 2 blue, 3 red
    Game 3: 2 red, 12 blue, 3 green
    Game 4: 20 green; 3 blue, 3 red, 3 green

we have Game 1 - (12 red, 3 green, 9 blue) = 12 * 3 * 9 = 324; Game 2 = 360; Game 3 = 72; Game 4 = 180; so the answer is 936.

## Approach
**Assume:**

Input is well-formatted.

**Initialize:**

    sum = 0
    id = 1

**Run:**

    For line l in input:
      max_map = {'r': 0, 'g': 0, 'b': 0}
      pos = index of first ' ' after ':'
      while pos < length(l):
        pos_end = index of first ' ' after pos
        num = int(l[pos + 1:pos_end])
        type = l[pos_end + 1]
        
        max_map[type] = max(max_map[type], num)

        pos = index of first ' ' after pos_end
      sum += max_map['r']*max_map['g']*max_map['b']
      id += 1

# Notes
The game IDs are all in order, so we don't actually need to parse them. The cube colors, however, are not.