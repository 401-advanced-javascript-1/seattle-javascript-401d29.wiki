There are a variety of ways to test components of your React application. Enzyme is a test package developed by the folks at AirBNB which provides a great test framework. Some following features are highlighted below.

### Shallow rendering
This is useful for unit testing. It involves using the shallow method to create a rendering of an object and then "finding" that object and comparing it to the rendering. Typical test notation like look as follows:

const component = shallow(<Component />);
component.find('DESIRED ELEMENT').to.equal(DESIRED OUTPUT);

There are a variety of additional assertions which can be found in the Enzyme docs.

### Shallow Mounting
Enzyme's rendering method allows users to generate HTML from React and provide assertions against the rendering. It is similar to the shallow rendering method, however it uses a third party resource for traversing and parsing through data. Sample rendering and assertion may look like:

const component = render(<Component />);
component.find('DESIRED ELEMENT').to.contain('VALUE');

Again, there are a variety of assertions which can be made against elements of your rendered component. 

### Snapshot testing
This is a great way to test states of a user interface. Generally this happens by taking a "snapshot" which is the state of the code at a given instance in time. This is then compared with the desired state which is stored alongside the test and compared for match. This is a great way to test React components. 