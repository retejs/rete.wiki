## Installing

The following files are required to run editor:

- _node-editor.js (or node-editor.min.js)_
- _node-editor.css_
- _menu.html_
- _view.html_

You can take lastest build at [D3NE.Surge.sh](https://d3ne.surge.sh) or latest version in [Releases](https://github.com/Ni55aN/D3-Node-Editor/releases). Add it and dependencies to your application.

```html
<script src="https://cdn.jsdelivr.net/npm/alight@0.14.0/alight.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/d3@4.10.2/build/d3.min.js"></script>
<script src="https://d3ne.surge.sh/node-editor.min.js"></script>
<link href="https://d3ne.surge.sh/node-editor.css"></link>
```

_menu.html_ and _view.html_ will be loaded after creation ContextMenu and NodeEditor instances in accordance with the paths indicated.

## Getting started

![Editor components](https://i.imgur.com/QwPTKUI.png)

Create needed [Sockets](https://github.com/Ni55aN/D3-Node-Editor/wiki/Sockets)
```js
var numSocket = new D3NE.Socket('number', 'Number value', 'hint');
```
Define them styles
```css
.socket.number{
    background: #96b38a
}
```
Create some [node builders](https://github.com/Ni55aN/D3-Node-Editor/wiki/Editor#node-builders)
```js
var builder = {
    number: function() {
    
        var out = new D3NE.Output('Number',numSocket); 
        var numControl = new D3NE.Control('<input type="number">',(element, control)=>{
            control.putData('num', 1);
         });

        return new D3NE.Node('Number')
                    .addControl(numControl)
                    .addOutput(out);
    },
    add: function(){
        return ...
    }
};
```
Initialize [context menu](https://github.com/Ni55aN/D3-Node-Editor/wiki/Context-menu) and [node editor](https://github.com/Ni55aN/D3-Node-Editor/wiki/Editor)
```js

var menu = new D3NE.ContextMenu('./menu.html',
                {
                'Actions':{
                    'Action': function(){alert('Subitem selected');}
                },
                'Nodes':{
                    'Number': builder.number, 
                    'Add': builder.add
                }
                });

 var nodeEditor = new D3NE.NodeEditor('demo@0.1.0', container, './view.html', builder, menu);
```
Use the [Engine](https://github.com/Ni55aN/D3-Node-Editor/wiki/Engine) to start processing the data (also [avaliable](https://github.com/Ni55aN/D3-Node-Engine) cross-platform Engine)
```js
 var engine = new D3NE.Engine('demo@0.1.0', {
    number: function(node, inputs, outputs){
        outputs[0] = node.data.num;
    },
    add: async function(node, inputs, outputs){
        await asyncTask();
    }
});
    
nodeEditor.eventListener.on('change', async function(){
    await engine.abort();            
    var status = await engine.process(nodeEditor.toJSON());            
});
```

## Dependencies
- [Angular light](https://github.com/lega911/angular-light)
- [D3.js](https://github.com/d3/d3)