# Pin Extractor

A simple Python program that extracts secret PIN codes from poems.

The program reads each line of a poem and:
- selects the nth word from the nth line
- counts the number of letters in that word
- combines the counts into a secret code

If a line does not contain enough words, the program adds `0` instead.

---

## Example

### Poem

Stars and the moon  
shine in the sky  
white and  
until the end of the night  

### Generated PIN

5202

---

## Features

- Works with multiple poems
- Handles missing words safely
- Uses loops, lists, conditions, and string methods

---

## Technologies

- Python
