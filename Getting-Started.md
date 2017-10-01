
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