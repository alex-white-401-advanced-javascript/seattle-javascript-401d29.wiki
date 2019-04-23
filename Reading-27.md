# React Testing and Deployment

## Static Rendering - Enzyme
* https://airbnb.io/enzyme/docs/api/render.html 
* Use enzyme's render function to generate HTML from your React tree, and analyze the resulting HTML structure.
* render returns a wrapper very similar to the other renderers in enzyme, mount and shallow

## Shallow Mounting - Enzyme
* https://airbnb.io/enzyme/docs/api/shallow.html 
* Shallow rendering is useful to constrain yourself to testing a component as a unit, and to ensure that your tests aren't indirectly asserting on behavior of child components.
* shallow(node[, options]) => ShallowWrapper
Arguments:
1. node (ReactElement): The node to render
2. options (Object [optional]):
* options.context: (Object [optional]): Context to be passed into the component
* options.disableLifecycleMethods: (Boolean [optional]): If set to true, componentDidMount is not called on the component, and componentDidUpdate is not called after setProps and setContext. Default to false.
Returns:
ShallowWrapper: The wrapper instance around the rendered output.

## Full Mounting - Enzyme
* https://airbnb.io/enzyme/docs/api/mount.html 
* Full DOM rendering is ideal for use cases where you have components that may interact with DOM APIs or need to test components that are wrapped in higher order components.

## Snapshot Testing
* https://jestjs.io/docs/en/snapshot-testing 
* Snapshot tests are a very useful tool whenever you want to make sure your UI does not change unexpectedly.
### Snapshot Testing with Jest
* Testing your React components. Instead of rendering the graphical UI, which would require building the entire app, you can use a test renderer to quickly generate a serializable value for your React tree.

## Deployment
### AWS CloudFront
* 01:31:00 on Front Row, John talks about deploying to AWS
* https://frontrowviews.com/Home/Event/Details/5c83054e5d3be224944b0a91
### Netlify
* This is a great site for deploying React apps that John showed us in class
* https://www.netlify.com/

## General notes and links
### Getting Started with React Styleguidist
* https://react-styleguidist.js.org/docs/getting-started.html
### debugging node with chrome
* https://gist.github.com/hingham/e1267985f9e6e9c4b1f4b7f37160b1ea#file-debugging-node-with-chrome
### How to continuously deploy a static website in style using GitHub and AWS
* https://medium.freecodecamp.org/how-to-continuously-deploy-a-static-website-in-style-using-github-and-aws-3df7ecb58d9c
### React Continuous Deployments with AWS CodePipeline
* https://medium.com/@jeffreyrussom/react-continuous-deployments-with-aws-codepipeline-f5034129ff0e