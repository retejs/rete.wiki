### Node templates

With the help of templates you can change the location or behaviour of the necessary elements inside the node (title / inputs / outputs / controls) or add your own. Templates are rendered using [Angular Light](http://angularlight.org/), so you can use all available directives or even define your own.

By default, each node has [a standart template](https://github.com/Ni55aN/D3-Node-Editor/blob/master/src/templates/node.pug). To define your template, you must specify it in the Component:
```js
var componentNum = new D3NE.Component("number", {
   template: template,
    ...
});
```
Then certain nodes created in this component will use your template. You can specify either a single template for each of the components, as well as an individual for a particular type of nodes.

In the scope of the template, an instance of the [Node](https://github.com/Ni55aN/D3-Node-Editor/blob/master/src/node.js) class is available. For example, next expression print the node's title
```html
{{node.title}}
```
Using `al-repeat` directive, it is necessary to display all inputs, outputs and controls. They also have some properties that you can use to add behavior. As in [that example](https://codepen.io/Ni55aN/pen/xPKegM), the number of connections to the socket is checked and a class `used` is assigned if there is at least one connection

```html
<div al-repeat="output in node.outputs" style="text-align: right">
     <div class="output-title">{{output.title}}</div>
     <div class="socket output {{output.socket.id}} {{output.connections.length>0?'used':''}}" 
                al-pick-output="al-pick-output"
                title="{{output.socket.name}} {{output.socket.hint}}">
    </div>
</div>
```

### Styling

This is displayed in standard styles

[![default](https://user-images.githubusercontent.com/8259641/31309345-974fc73e-ab8d-11e7-829e-45140a238801.png)](https://user-images.githubusercontent.com/8259641/31309345-974fc73e-ab8d-11e7-829e-45140a238801.png) 

If you prefer a different look, then you can override class properties or completely replace the file with the styles on your own.The following screenshot shows the appearance of the nodes to the [UE4 Style example](https://codepen.io/Ni55aN/pen/xPKegM)

 [![ue4](https://user-images.githubusercontent.com/8259641/29428653-a20caf4e-8396-11e7-8c2b-4f247a2d7738.png)](https://user-images.githubusercontent.com/8259641/29428653-a20caf4e-8396-11e7-8c2b-4f247a2d7738.png)

As you can see, the styles have been changed not only for nodes, but for connections and background