## Agile Development
- Waterfall method has historically been the most popular version of the systems development lifecycle
- Waterfall is best used for simple, unchanging products
- Waterfall doesn't handle change well
- Agile methodologies are open to changes over time and encourage constant feedback from end users
- Individuals and interactions over processes and tools
- Working software over comprehensive documentation
- Customer collaboration over contract negotiation
- Responding to change over following a plan
- Scrum is a subset of agile. It's an iterative software development method used to manage software and product development. Scrum master manages this project. Scrum uses sprint planning, daily standup, sprint demos, and sprint retros.
- Scrum advantages: more transparency, increased team accountability, easy to accommodate changes
- Scrum disadvantages: risk lengthy dev process, poorly defined tasks lead to inaccuracies

## Practice:
- Create a function that takes in a number of sets of parens and returns back an array of the possible parenthetical combinations. (ie, if given 1, return `()`. If given 3, return `((())), (())(), ()(()), ()()(), (()())`).
- First, need to find the pattern (can go one around it, one left, one right). Iterating over the array you just examined to solve the next number. Becomes a recursive solution.


