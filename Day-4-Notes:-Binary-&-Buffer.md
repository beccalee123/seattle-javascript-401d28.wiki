## Housekeeping
Only need to get half points on all of our labs to actually pass the class. 

Sunday after project week is the last day to turn in assignments from the first half of class.

Code challenges can only be resubmitted 10 days after they were due.

Remember to take breaks!

**Look up what recursion means**

It's a good idea to look at jest documentation for how to test an error, rather than to take to stack overflow or something similar

## Binary

Counting in binary: https://i.imgur.com/NQPrUsI.gifv

Trick to creating a binary number:

Example, 157 would be...

write out...
265 128 64 32 16 8 4 2 1
 0   1   0  0  1 1 1 0 1

- Efficiency of algorithms and data storage is important since you'll have a limited amount of Bytes
- Little Endian and Big Endian speak to the order in which you fill holes in memory (either left to right/right to left OR top down/bottom up). It doesn't actually matter which way you go from, there just should be order. The naming convention comes from the war over which side of the hard-boiled eggs to crack in Gulliver's Travels.
- The important part is to know what your OS does and follow that convention
- When you delete something in memory, it leaves a hole. It'll eventually fill in, but it doesn't happen in real time. Typically your computer will then look for the next series of the number of spaces needed in a row and put new info there.

## Buffers
- A buffer, character by character, is a numerical representation of the characters

## Demo
```
'use strict';

const os = require ('os');
console.log(os.endianness()); //will return your system as LE or BE

for (let i = 0; i < 9; i++) {
  console.log(i.toString(2).padStart(4,0); //this will use base 2 (can change this to 16 to see hex) and will pad the start to nibbles (pass in 4 to say how long it should be, and 0 to fill empty spaces), and then the console will return the binary numbers up to 9
}

let buffer = Buffer.from('John is Bald');
console.log(buffer); // you can then reference the hex codes table to see that the correct letters are returned. The spaces between won't exist. Buffers are essentially an array of hex codes
console.log(buffer.toString()); //Should return the actual string

let stringifyBuffer = buffer => {
  let str = '';
  for(let char of buffer) {
    str += String.fromCharCode(char); 
  }
  return str;
}

buffer[0] = 80; //this would mutate the string. If we changed it to 0x50 you'd get a hex value

console.log(stringifyBuffer(buffer)); //should print actual string, but doesn't use toString

console.log(buffer);
console.log(buffer.readInt16LE(1)); // the 16 tells it how many bytes to do at a time (2 of them), and the LE is telling it to read it Little Endian. We can use a programming calculator to translate this

let arr = [1,2,3];
for(let num of arr) {console.log(num);}
//^we'll turn this into a buffer and write a file

fs.writeFile('newfilepath', buffer, (err,data) => { //could enter cat filepath into the console to see what's in it
  if(err) {throw err;}
  console.log(data);
});
```
- Most methods in JS can be created on your own, such as what we did instead of toString above
- For lab, we'll write code using buffers. Yikes.
- Buffer always gives hex numbers, but you can _replace_ buffer items with ASCII keys
- Figure out what you want to write, then figure out to write it to buffer

## Thursday Whiteboarding Info:
- Ask each other questions
- Use grading rubric to grade each other
  - Our final uses this same rubric
- We should timebox to a half hour or 45 minutes each

## Code Review:
- https://www.youtube.com/watch?v=u7Az2RqAO4E&list=PLVngfM2hsbi-kJH9daenyDavZ-zErnhHL&index=14&t=0s

