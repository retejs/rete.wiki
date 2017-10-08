![components](https://camo.githubusercontent.com/8491f689a4a14e3c4bc3956ec9b41f22afac6780/68747470733a2f2f692e696d6775722e636f6d2f517750544b55492e706e67)

NodeEditor presents an area with nodes and connections beetween their sockets:
- Available interaction with the working area (moving, zoom) and managing nodes/groups (move, add, delete)
- Each node can have inputs and outputs through which connections to other nodes are created
- Nodes can be placed in [groups](https://github.com/Ni55aN/D3-Node-Editor/wiki/Groups)
- you can handle editor [events](https://github.com/Ni55aN/D3-Node-Editor/wiki/Events)
- All editor data can be [exported and imported](https://github.com/Ni55aN/D3-Node-Editor/wiki/Editor#exportimport-data) from JSON format

Create the instance of NodeEditor:
```js
var nodeEditor = new D3NE.NodeEditor('demo@0.1.0', container, './view.html', builder, menu);
```
The `demo@0.1.0` parameter is the [identifier](https://github.com/Ni55aN/D3-Node-Editor/wiki/Editor#identifier) of your app/editor

The `container` is a simple HTMLelement (div, usually)

The `./view.html` parameter is a path to view.html template. It is can be path to locally placed file or `https://d3ne.surge.sh/view.html` with last build (be careful, it can be unstable)

[The `builder`](https://github.com/Ni55aN/D3-Node-Editor/wiki/Editor#node-builders) is an object that contains a key (node ​​identifier) ​​and a function (it must return an [Node instance](https://github.com/Ni55aN/D3-Node-Editor/wiki/Nodes))

The `menu` is a [ContextMenu instance](https://github.com/Ni55aN/D3-Node-Editor/wiki/Context-menu)

## Identifier

Identifier consists of the name and version. If the name is clear, then the version is needed to control the import of data into your editor, since the data to previous versions can be incompatible with the current version of your editor (where the main role is played by the Node builders, see below). The same rule exists for the [Engine](https://github.com/Ni55aN/D3-Node-Editor/wiki/Engine), which allows to prevent incompatibility of data with implementations in [node workers](https://github.com/Ni55aN/D3-Node-Editor/wiki/Engine#node-workers)

## Node builders

These functions must return an [Node instance](https://github.com/Ni55aN/D3-Node-Editor/wiki/Nodes) and are necessary for the editor [to restore](https://github.com/Ni55aN/D3-Node-Editor/wiki/Editor#exportimport-data) all nodes from the JSON data, since the JSON data should store only static information and not the logic of the nodes.

```js

var builder = {
        number: function() {
            // ...
            return new D3NE.Node('Number');
        },
        add: function() {
            // ...
            return new D3NE.Node('Add')
        }
    }
```
The keys must match node's name in lowercase


## Export/import data

To save the added nodes in the editor and all connections / groups to them simply call the `toJSON` method of the object *NodeEditor*
```js
var data = editor.toJSON()
```
Tht data have about the following structure:
```json
{  
   "id":"demo@0.1.0",
   "nodes":{  
      "1":{  
         "id":1,
         "data":{"num":1},
         "group":null,
         "inputs":[],
         "outputs":[  
            {"connections":[  
                  {"node":3, "input":0 }
            ]}
         ],
         "position":[ 80, 200 ],
         "title":"Number"
      }
   },
   "groups":{ }
}
```

With the same success you can restore the contents of the editor using this data (provided that the versions of your data and the editor are the same)
```js
editor.fromJSON(data);
```
In the case of different identifiers in `data` and the `editor`, the method `fromJSON` throws an exception. You must catch it and notify the user or try to fit the data to a new version of your editor

## View

The [EditorView](https://github.com/Ni55aN/D3-Node-Editor/blob/master/src/editorview.js) class is responsible for displaying the editor view. You can call the following methods to change the behavior of the editor:
```js
editor.view.zoomAt(nodes); // adjust the view to display all listed nodes on the screen
editor.view.setScaleExtent(0.1,1); // change the minimum and maximum scale values
editor.view.setTranslateExtent(-1000,-1000, 1000, 1000); /// change left, top, right and bottom borders. In this case, the work area will be equal to 2000x2000 px
