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
- You can also find practice questions here: https://github.com/codefellows/seattle-javascript-401d28/blob/master/reference/interview-tips/whiteboard-questions.md

## Code Review
- See video (10:42am) for John's tests
- It's good practice to have 1-2 expects statements in your test to be robust, but more than that can be problematic
- May make sense to have different test suites for different components

## Deploying, cont'
- Add the aws.yml file to gitignore
- Add info to your .env file (see video, 11am)
- `npm install -g @johnfellows/aws-tools`, then `aws-react-yaml` reads your env file and adds it to the file
- Go to cloudformation > create stack > upload a template > name stack > confirm parameters are provided > hit next twice > acknowledge that it can do stuff > then it will create. Could take up to half an hour. > It will add buckets > cloudfront will get something added > then we can click a link and we'll have a live site
- Reminder: it's good to set up a prepaid visa card or something along those lines since it can get expensive once you start getting traffic

## Demo
Started around 11:20 on video



