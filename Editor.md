![components](https://camo.githubusercontent.com/8491f689a4a14e3c4bc3956ec9b41f22afac6780/68747470733a2f2f692e696d6775722e636f6d2f517750544b55492e706e67)

NodeEditor presents an area with nodes and connections beetween their sockets. Available interaction with the working area (moving, zoom) and managing nodes/groups (move, add, delete). Each node can have inputs and outputs through which connections to other nodes are created. Nodes can be placed in groups. All editor data can be exported and imported from JSON format.

Create the instance of NodeEditor:
```js
var nodeEditor = new D3NE.NodeEditor('demo@0.1.0', container, './view.html', builder, menu);
```
The `demo@0.1.0` parameter is the identifier of your app/editor which consists of the name and version. If the name is clear, then the version is needed to control the import of data into your editor, since the data to previous versions can be incompatible with the current version of your editor (where the main role is played by the Node builders, see below)

The `container` is a simple HTMLelement (div, usually)

The `./view.html` parameter is a path to view.html template. It is can be path to locally placed file or `https://d3ne.surge.sh/view.html` with last build (be careful, it can be unstable)

The `builder` is an object that contains a key (node ​​identifier) ​​and a function (it must return an [Node instance](https://github.com/Ni55aN/D3-Node-Editor/wiki/Nodes))

The `menu` is a [ContextMenu instance](https://github.com/Ni55aN/D3-Node-Editor/wiki/Context-menu)

## Node builders