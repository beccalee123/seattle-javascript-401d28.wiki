## What are hashtables?
- A data structure that utilizes KVPs. Each not or bucket has both a key and a value
- Used to store the key and quickly retrieve the value
- Allows you to do a lookup in an O(1) time complexity

## Terminology:
- Hash: the result of an algorithm taking an incoming string and converting it to a value. In the case of a hash table, it's used to determine the index of the array
- Buckets: What is contained in each index of the hashtable array. Each index is a bucket, and each bucket can contain multiple KVPs is a collision occurs
- Collision: what happens when more than one key gets hashed to the same location in the hashtable
- Perfect Hash: a hash table that never has collisions

## Internal Methods:
- Add()- adds a new KVP to the hash table
- Find()- takes in a key, gets the hash, and goes to the index location specified
- Contains()- accepts a key and returns a bool about whether the key exists in the hash table or not
- GetHash()- accepts a key as a string, conducts the hash, and returns the idx where the KVP should be placed