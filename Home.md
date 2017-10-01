**D3 Node Editor** (**D3NE**) is a multipurpose library for visual programming. **D3NE** allows you to create node-based editor directly in the browser. You can define nodes and workers that allow users to create instructions for processing data in your editor without a single line of code.

### Installing

The following files are required to run editor:
- _node-editor.js (or node-editor.min.js)_
- _node-editor.css_
- _menu.html_
- _view.html_

You can take lastest build at [d3ne.surge.sh](D3NE.Surge.sh) or latest version in [Releases](https://github.com/Ni55aN/D3-Node-Editor/releases) and add it to your application.

```html
<script src="https://d3ne.surge.sh/node-editor.min.js"></script>
<link href="https://d3ne.surge.sh/node-editor.css" rel="stylesheet" type="text/css"></link>
```

### Usage

Create needed sockets
```js
var numSocket = new D3NE.Socket('number', 'Number value', 'hint');
```
Define them styles
```css
.socket.number{
    background: #96b38a
}
```
Create some node builders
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
And create NodeEditor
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
Use the Engine to start processing the data (also [avaliable](https://github.com/Ni55aN/D3-Node-Engine) cross-platform Engine)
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

### Demo
- [Simple math](https://codepen.io/Ni55aN/pen/jBEKBQ)

### Dependencies
- [Angular light](https://github.com/lega911/angular-light)
- [D3.js](https://github.com/d3/d3)