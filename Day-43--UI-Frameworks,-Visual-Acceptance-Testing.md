## Visual Acceptance Testing
- Can we ship it?
- Checks for uniformity across platforms
- Compares product against client design specs
- Ensure no unexpected changes have occurred between versions
- Examples from school: snapshot testing, chocolate pizza
- Other examples: multi-browser support, environment testing, refactoring front-end, focus group reviews, apps on different OS'
- Humans can experience Change Blindness and miss changes, but machines are good at it!
- PhantomCSS:
  - PhantomJS is a headless browser for automation
  - CasperJS contains navigation actions
  - ResembleJS compares current screenshots to baseline
- Chromatic:
  - Install the package
  - Add a config file
  - Import into your file
  - Run from command line to save an image and compare
  - Will give you a layered comparison to show the difference

## PHP
- Scripting languages: JS, Python, bash, PHP, PERL
- Scripting has a lot of compilation steps, whereas things like Java and C# just need to convert to byte code to run
- Scripting languages can be used in almost any environment
- They're also good for quicker development and smaller pieces because they take up less space
- A script is more of a one-liner that does one small thing. When you start having it do more things, it becomes more of an application
- Apache Server:
  - Lets you run unlimited websites from one server
  - Only serves static stuff
  - Dynamic apps (kind of). These are shelled out and spit out
  - Can do about 20 requests per second, whereas an express server can do 500 per second
  - Apache always listens on PORT 80

## Today's Lab
- Will need to do a real basic about me page with gatsby in addition to our group lab