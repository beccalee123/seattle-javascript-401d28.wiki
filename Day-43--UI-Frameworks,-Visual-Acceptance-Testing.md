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

