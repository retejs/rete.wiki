![context menu](https://i.imgur.com/pxVyXk7.png)

Using the context menu, you can add and delete groups / nodes, and also call your functions. With the LMB you can open the menu with the list of nodes and actions you defined. Right-clicking on a group or node you can open the corresponding menu.

```js
var menu = new D3NE.ContextMenu('./menu.html',
            {
                'Values':{
                    'Number': builder.number, 
                    'Action': function(){alert('Subitem selected');}
                },
                'Add': builder.add
            }
);
```
The first parameter is a path to `menu.html` template.

The second is a object with functions, where key is a name of item and must have object with subitems or function. Functions can return [Node instance](https://github.com/Ni55aN/D3-Node-Editor/wiki/Nodes) or just do something else (`builder.number` and `builder.add` are the [node builders](https://github.com/Ni55aN/D3-Node-Editor/wiki/Editor#node-builders)). In the first case, the node will be placed next to the cursor.

