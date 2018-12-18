# Test Driven Development (TDD)

## What is TDD?
Test Driven Development (TDD), is an approach to writing software, in which you write tests _before_ writing your application code.

## What are the benefits of TDD?
1. It makes debugging easier. The tests you're writing will help you avoid bugs _and_ make it easier to track down the bugs you do encounter more efficiently.
2. TDD forces you to think clearly about what you're going to code before you code it. This will help you reign in the scope of your functions, think about the details of what you need to achieve, and get clarity on the problems you're trying to solve with your code.
3. It saves time! It seems counter-intuitive that writing tests before writing code (a whole extra step) would save time, but ultimately, in many situations, the time you spend writing tests will be lesser than the time you _would have_ spent on complicated debugging issues. 

## What are the 3 big steps in TDD?
1. Red: Write a test, make sure it breaks
2. Green: Write code that passes the test in the easiest way possible.
3. Refactor: Work on DRYing out your code and optimizing it, making sure that all tests still pass.

## How to get started (an overview)
1. Install node and set up/install your testing modules/files (in 401, we use jest and Travis)
2. Break down your problem domain. What functionality do you need to create your project? Write it out in bite-sized pieces to help you decide where to begin.
3. Decide how to structure your code. Does everything need to be in one file or can you break it into different modules? How many?
4. Create your files. You'll need to make both your modules and your testing files.
5. Write your tests! Keep it simple. 
6. Check if it passes. It shouldn't (you don't want it to!).
7. Write the code that corresponds with the test. Again- keep it simple!
8. Check if it passes. If it does, job well done! You can improve your code/tests. If not, keeping working at it!
9. Once you initial test passes, think about the edge cases. What other possible things could someone pass to the function that you _don't want_ to pass? Account for those!
10. Adjust your code to work with your newer, more robust tests
11. DRY your code and make sure your new, slick, optimized code still passes your tests.