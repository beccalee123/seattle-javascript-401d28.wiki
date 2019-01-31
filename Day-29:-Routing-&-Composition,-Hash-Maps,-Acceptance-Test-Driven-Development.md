## Acceptance Test Driven Development / ATDD
- Brings users into the test design process before code is started
- Ensures ALL project members are clear on full project scope
- Failing tests provide quick feedback
- Dev focused
- Does the system do what it's supposed to do?
- 3 steps:
  - Discuss
  - Develop
  - Deliver, then repeat
- Tests earlier

## Recursion:
- Check this out for good practice: https://www.geeksforgeeks.org/recursion/
- When you're getting deep into nested loops, it's a good sign that recursion may help

## Hash Tables
- Obj{}, set(), and map() are all hash tables under the hood
- Hash tables contain buckets. Buckets can hold n values.
- Have to declare the number of buckets
- If you knew which bucket an item was is, you could find an item in a single lookup
- You can use hashing algorithms and you'll get the same bucket number back every time
- The hashing should be enough to be unique
- When two items have to go in the same bucket, it's called a collision
- Inside of a bucket, if you have a collision, you'll create a linked list
- The lookup is 0(1), assuming you won't have collisions
- The accepted number of buckets in a hash table is 1024
- 