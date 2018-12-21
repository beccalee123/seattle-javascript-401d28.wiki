Reminder:

//review video for code review of yesterday's lab//


## Big O
- Big O is a fancy way of measuring operational complexity 
- It measures along two axes: time and space
  - time is how many times it runs
  - space is how much space it takes.
  - We should try to do this in the least amount of cycles and using the least amount of energy
- Going forward we'll start analyzing this on our whiteboards
- Common mistake: defining big O before you code but not proving it when you're done
- The letter O is used because the growth rate of a function is also referred to as the order of the function.
- Space refers to how much space something takes
```
for (let i = 0; i < 9; i++) { // < this runs 1 time. In this 4 loop, the i < 9 is constant. It will only ever run this many times.
  console.log(i); // < this runs 10 times
}
//^ This is O(1). It's constant. Anything that ALWAYS runs a specified number of times will be an O of 1

function doTheThing(n){
  for(let i = 1; i < n; i++){
    console.log(i); //< this like will run n times. It is NOT constant.
  }
}

doTheThing(10);

function findThePerson(arr) {
  for(let i = 0; i < arr.length; i++){
    if(arr[i] === 'JOHN') {return arr[i];}
  }
}

findThePerson([]);

//^ The above examples are O(n) because they will run as many times as the input specifies

function squares(list){
  for(let i = 0; i < list.length; i++){ //< this runs once
    for(let j = 0; j < list.length; j++){ //< this runs n times
      console.log(`${list[i]}*{list[j]} = ${list[i]} * ${list[j]}`}; //< this is n*n
    }
  }
}

let list = [1, 2, 3, 4]; //< this is 0(1) since it's constant
let betterList = [...list, 15]; //< this is 0(n) since it varies based on input
squares(list);
//^ the above is O(n2)

let matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]];
for(let i = 0; i < matrix.length; i++){ //< this runs onces
  for(let j = 0; j < matrix[i].length; j++){ //this runs n times
    console.log(matrix[i][j]); //<this runs a varying amount of times, let's say m since it's not the same as above
  }
}
//^ the above is O(n) because it will run a varied amount of specified times

let listOf

```
- Essentially the deeper you go with the same input, the bigger it will be?
- When you're doing your truth table, take a closer look at how many times you're running it
- The O(1) would be preferable to the O(n) or O(n2);
- Our goal will be O(1) whenever we can manage it. O(2n) is the worst. You'll basically never solve it.
- If you're doing a binary search log(n) is pretty solid

## Linked Lists
- This is one of the few data structures you'll actually use regularly as a front-end dev
- Arrays have to be stored contiguously in memory
- Other languages DON'T HAVE A NATIVE PUSH METHOD (so some devs are lazy and just make a huge array and then fill it with less stuff)
- A linked list is a bunch of arrays of 1 (but actually nodes) that point to each other, so it lets us get away from this problem
- You can essentially construct what looks like an array but uses single points in memory
- Single linked lists go in one direction
- Doubly linked lists go in two directions
- A carousel can be made using linked lists!
- Linked lists can point to items in other linked lists
- Linked lists will always be traversed with while loops.
```
const util = require('util')

class Node {
  constructor(value) {
    this.value = value;
    this.next = null;
  }
}

class LinkedList {
  constructor(){
    this.head = null;
  }
  add(value) {
    let node = new Node(value);
    if( ! this.head ) {
      this.head = node; 
      return;
    }
    let current = head; //< current refers to the current node you're referencing
    while(current.next) {
      //Do some work
      current = current.next; // <If you have a next, set current to the next one
    }
    current.next = node; // <this ends the list
//^ we will write the above (starting at let current = head) EVERY TIME we need to traverse through a linked list
  }

}

let list = new LinkedList();
list.add('John');
list.add('Cathy');
list.add('Zach');
list.add(4);

console.log(util.inspect(list, {depth:10}));// this lets you go as deep as you want so you can see the whole thing
```
## Weekend Labs
- Linked List is due on Thursday morning (do it over the weekend)
- Bitmap file lab:
  - we'll be transforming images using a buffer and bitmap file
  - there will be starter code to help us through, but we NEED to read the bitmap specs and will have to figure a bunch of stuff out. The starter code isn't complete.
  - We can change pixels OR colors bit by bit
  - A good proof of concept would be just turning the whole picture black by changing the color
  - All colors are rgb so you can change the values of them