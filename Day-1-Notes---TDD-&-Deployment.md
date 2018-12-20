## Housekeeping:
- We’ll be paired for code challenges, but primarily working solo for labs (but we can pair- we just need to note it in our docs)
- Code Challenges- 2 hours, warm-ups and design challenges: half hour each, labs 5-7 hours.
- Will need to timebox things. Put your focus on the correct areas.
- Warmups will take MUCH longer the first time. But they’ll be the same and will get easier with time.
- Warm-ups are an effort grade- they don’t have to be perfect, but they should have a solid attempt
- These help us get ready for our final
- These are due daily. NOT just before class the following day
- These can NOT be resubmitted
- For paired exercises, you can whiteboard together most days (except Thursdays when we do it interview style)
- The code part is independent
- Both people must submit independently
- No lates on reading assignments or career stuff

## Recommendations:
- Start each lab by downloading the lab and deploying it, then set up the README and submit
- You can then resubmit all you want and still get full points
- We’ll usually need to copy config files into our lab from our local class repo
- Utilize the references folder- tons of good info here!
- Do a daily fetch for the forked repo

## Readings/Wiki:
- We will do our reading responses in a wiki in our forked class repo. We’ll turn in a link to our created wiki pages
- May make sense to do class notes in our wiki as well

Node is a runtime environment
Node uses the v8 engine (so does Chrome, Safari)
We run code in an environment
The engine makes it happen
Contains a runtime environment, so it can take in a file as a parameter, take it as an argument, compiles the code, and spits it back out
Any JS file we create on the server side is basically a file of commands we give to the browser to run

If you’re ever stuck in VIM, use `:q!` to exit

## Shell notes:
Things like node can take a file in as a parameter, takes the file as an argument, compiles the code and spits it back out.
Your shell is an environment
Each instance of the shell that you open is a new environment
Node runs inside shell as another application

Quokka is an extension you can use in VSCode
It shows inline as you type what will happen
Helpful for determining if you’re getting the expected output

## Test Driven Development:
### Things we need to think about:
- Write tests. First! (ideally)
- As little code as you can
- Longer to write, but less time to debug. Ultimately faster!

When you make a package.json you’re creating the environment

## Test example:

In command line:
`npm init`
For test command use `jest --verbose --coverage`
// Verbose shows you all the output and coverage shows you how good your test was (but take it with a grain of salt
`npm i jest`
// Installs jest to the file we’re working in
`cat filename` prints out what’s in the file
`npm test`
Make a new file in your file called _tests_
Then make an add.test.js file

In package.json file:
Under scripts add `“test-watch”: “jest --watchAll --verbose --coverage”`

In add.test.js file:
Write your tests!
``` ‘use strict’;
Const adder = require(‘../add.js’);
console.log({adder})
//this turns adder into an object
describe(‘adder module`, () => {
It (‘requires numeric input’, () => {
	let expected = null;
	let sum = adder.add(‘word, 3’);
	expect(sum).toEqual(expected);
});

It (‘defaults all inputs to zero no numbers given’ () => {
	let expected = 0;
	let sum = adder.add();
	expect(sum).toEqual(expected);
});

It (‘defaults all inputs to zero if not given’ () => {
	Let expected = 1;
	Let sum = adder.add(1);
	expect(sum).toEqual(expected);
});

// Happy path test
it(‘can add 2 numbers’, () => {
	Let exprected = 2;
	Let sum = adder.add(1,1);
	expect(sum).toEqual(expected);
})
});```

In your js file:

	```const math = {};
	// this initializes the object
	// this is the node version of window in the browser. This needs to be declared as an export

math.add = (a,b) => {
	If(typeof a !== ‘number’ || typeof b !== ‘number’){return null;}
		Return a+b;
	};
Modules.export = math
```


Start thinking about how can modularize code. How can we make it easier to consume and reuse?

Note: `!!` makes things truthy

## Deployment:

### How to do a deployment for our lab assignments:
1. Reference lab00 in our class lab org
2. Open lab, fork it.
3. Clone it
4. Go into folder
5. `npm i`
6. Index.js is a basic node express server, with a request handler, and pol.js function)
7. Pol.js will have just the pol function?
8. export PORT=3000
9. We’re not specifying this in our code since Heroku will provide it for us
10. Run `node index.js` in terminal
11. `http http://localhost:3000`
12. In index.test.js, we have our tests, which will test if our server is working
13. Make sure your .travis.yml file is included
14. Node has start and test built in so you can just run `test` or `lint`
15. If it’s not an auto-included package (basically anything but the above), you need to do npm run packagename
16. Do your ACP
17. Go to travis-ci.com and open up the file
18. If the lint test runs with no output, you’re in good shape. It only outputs errors
19. Click on build unknown, change to markdown, copy, then paste into README. Update link, while you’re at it. Heck, update a bunch of links while you’re at it!
20. In terminal, `heroku create becca-labnumber-labname`
21. Go to heroku and see if it exists (it should)
22. You can do git remote -v to see the new heroku git creation
23. `git push heroku master`
24. `heroku open`
25. For this lab, we should see “true” on the screen
26. Update heroku link in README
27. If you want you can connect the heroku app to your github account

## Process for testing:
Red
Green
Refactor

DRY it out after it works. THEN make the code work well

## Code challenge:
Still need to turn in travis link
Problem domain > Visual > Algo > Code
