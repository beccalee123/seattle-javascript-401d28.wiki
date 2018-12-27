# About Binary & Buffer

## What is Buffer?
Buffer is a class included in the Node.js API that allows us to manipulate or interact with streams of binary data.

When data is being moved around, sometimes the processing can work through the data faster than the data is arriving. The waiting area is a physical location on your computer (usually in RAM). This waiting area is the buffer.

## What is Binary Data?
Computers store and represent data in binaries, which are collections of 0s and 1s. Your computer can convert these 0s and 1s using a simple binary numeral system. For strings, the computer will reference Character Codes or Code Points. For example, the character L is represented with the number 76, which, in the binary system, would be represented with 0s and 1s (01001100, to be exact). They also use character encoding, such as UTF-8, which states that the character should be encoded in bytes.

## What is Stream?
In Node.js, Stream is a sequence of data being moved from one point to the other over time. It allows us to process huge chunks of data without having to wait for _all_ of it to be processed. For our context, it means binary data is being moved in the file system.

---
[This page was created referencing "Do you want a better understanding of Buffer in Node.js? Check this out." by Justice Mba](https://medium.freecodecamp.org/do-you-want-a-better-understanding-of-buffer-in-node-js-check-this-out-2e29de2968e8)

