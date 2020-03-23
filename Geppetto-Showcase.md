Geppetto's showcase of components & features is currently being developed in the [splitRefactoring](github.com/openworm/geppetto-client/tree/splitRefactoring) branch.

To contribute you just need to add an entry to [this](https://github.com/openworm/geppetto-client/blob/splitRefactoring/geppetto-showcase/ui/DrawerContent.js#L48) object, under the appropriated key ("interface" or "controls") and point it to the component you want to showcase.

Feel free to suggest any changes you would like to see applied

## Problems/Questions
Everything should work just fine but if it doesn't this are some typical problems/questions:
- How do I get a Geppetto Model?
1. Go to the application from which you want to copy the model from
2. Open the web broweser developers console
3. Copy `Model.wrappedObj` to a json file ('model.json').
4. Import the json file `import model from './model.json';` to your showcase component
4. Do `GEPPETTO.Manager.loadModel(model)` in your showcase component constructor to load the model

- My component works fine in application X but does not work in the showcase:

One possibility is that the webpack.config.js is not performing some action that the environment where you worked on your component (lets say Geppetto Application) does. 

It might happen as well that the component to showcase still depends partially on some Geppetto global.  
To fix that you might want to mock the needed methods [here](https://github.com/openworm/geppetto-client/blob/splitRefactoring/geppetto-showcase/ui/DrawerContent.js#L48).


