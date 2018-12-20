# Mocking with Jest: An Overview

## What is Mocking?
Mocking is a technique to isolate test subjects by replacing dependencies with objects that you can control and inspect.

## Why do we do it?
The goal for mocking is to replace something we don’t control with something we do.

## Features provided by the Mock Function:
1. Capture calls
2. Set return values
3. Change the implementation

## What can we do with it?
1. Test and capture calls (in tandem with Jest Expect)
2. Change the return value, implementation, or promise resolution

## Common uses
- Dependency Injection: directly pass a mock function as an argument to the function you're testing. You can then run tests and assert how the moc was called and with what arguments.
- Mocking Modules and Functions: Using one of following three main types of modules, you can create a mock function:
  - `jest.fn`, which lets you mock a function
  - `jest.mock`, which lets you mock a module
  - `jest.spyOn`, which lets you spy or mock a function

---
Based on [Understanding Jest Mocks by Rich Hanlon II](https://medium.com/@rickhanlonii/understanding-jest-mocks-f0046c68e53c)