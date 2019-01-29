## React review
- Try to make more folders
- When you're importing your own files, use .js at the end of the file name to signal that it's your file
- It's a good idea to use folders for organization when you're getting more serious about the modularization. That way if you have a header js file, a header scss file, and a header redux file, they can all live in the same folder and it'll be easier to find them
- A particularly good pattern might be to call in files to your app.js as the folder path, in your component folder, create one file by name that contains the actual content, and another that calls it in. That way you can keep your imports clean, but not run into the issue of not being able to differentiate index files while you're trying to work on real code
- In SASS &. means anything inside of the prior declaration. You can nest classes! It essentially signifies that an element has multiple classes on it
- May be good to review the video to see John's smarter way of handling the counter
- Ultimately, there's no right or wrong way to handle things like folder structure, but you'll likely follow your company's rules

## Testing Demo
- Enzyme simulates the browser
- Travis can't do UI testing
- We won't do UI testing, just unit testing
- index.js always brings in the app and renders to the DOM
- app.js pulls in the component the app wants to render
- Can do `<> </>` instead of `<React.Fragment> </>` (which we use instead of `<div> </div>`
- If you don't need a class in your app (like for something without state), can do something like...
```js
import React from "react";
import Thing from "./thing.js";
import "../styles/app.scss";

export default propr => {
  return(
    <>
      <Thing />
    </>
  );
};
```
- Reminder: state is immutable
- When testing, important to check that your wiring works
- Enzyme is included in code sandbox
- React-Scripts brings in a TON of stuff
- In code sandbox, click add dependency and bring in enzyme and enzyme-adaptor-react-16
- In src folder, create a new folder called `setupTests.js`
  - This file is created in that folder and with that name SPECIFICALLY because it's the React convention
  - When jest runs, it'll find this file and set up a bunch of local variables.
- In that file...
```js
import Enzyme, {shallow, render, mount} from 'enzyme';
import Adapter from 'enzyme-adapter-react-16';

Enzyme.configure({adapter: new Adapter()});

global.shallow = shallow;
global.render = render;
gloabl.mount = mount;
global.rootDirectory = __dirname;
```
- The above code is required for EVERY react test you run. By putting everything in this specified folder, you don't need to add this in every test file
- Create a new folder called `__tests__` in the `src` folder. Then make subfolders that match the overall file structure. Helps keep things organized and easy to find.
- Create a test file
```js
import React from 'react';

import renderer from 'react-test-renderer';
import Thing from '../../../components/thing';

describe('<Thing/>', () => {
  // This is a good first test since it helps you see that everything is wired correctly
  it('is alive', () => {
    expect(true).toBeTruthy();
  });  

  it('is extra alive', () => {
    let component = shallow(<Thing/>); // shallow doesn't let you interact
    expect(component.find('span').exists()).toBeTruthy();
  });

  it('is changes state on a click', () => {
    let component = mount(<Thing/>); // mount lets you interact with it. It returns back a live component
    let button = component.find('button');
    button.simulate('click');
    expect(component.state('stuff')).toBe(false);
    expect(component.find('span').text()).toContain('false');
  });

  // Snapshotting - this renders it and creates a file to compare to
  it('renders correctly', () => {
    const tree = renderer.create(<Thing/>).toJSON();
    expect(tree).toMatchSnapshot();
  });
});

```
- We'll have to download our sandbox to test on Travis
- Snapshot tests will ALWAYS pass on the first attempt since it's creating a snapshot. But then you'll need to match every time to pass
- You CANNOT test snapshots in code sandbox
- All the testing above should pass on Travis

## AWS Deployment Demo
- do an `npm run build`. It'll create a new folder called `build`
- The build takes all of React and all of CSS and creates that folder
- After doing this, you could run live-server and see your code
- The build files can be deployed to AWS to make an actual website
- Today we'll look at s3. s3 is like a collection of buckets, and the buckets store file
- Create bucket > provide info > Grant access (so the TAs can grade) > click into bucket > upload the build files (you may have to make subfolders and drop things from the local subfolders into those, rather than just dumping your whole build folder) > make all files public > buckets > properties > hosting > fill it out > check if it worked!
- The cloud basically finds something from the hosting server, then stores it on a more local server. It essentially stores regional copies. There are basically millions of little servers all over the world, which is how people can get stuff so fast


- The DevOps way looks... a little different 
- We'll use cloudfront
- Cloud formation will set up a script that does everything for us.
- DevOps folks typically work in the space of getting code deployed. For example, they'll give you a webpack file you can't touch.
- The AWS zip John sent us can be used as a template. The brackets indicate what we need to change
- To get github OAuth token, go to settings > dev settings > and personal access tokens > then provide a description > give access to repo (that's it) > hit generate token > copy to the yml file
- AWS.yml file should be added to gitignore so no one can grab your token
- In AWS, go to services > CloudFormation > Create Stack > Upload a template > Upload the file we just made > Hit next > ...some other stuff, tbd

## For today's lab...
- Just do s3
- We'll do the automated way once we finish learning the other method
- 
