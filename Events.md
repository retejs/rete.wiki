There may be cases when it is necessary not only to perform some action on the event, decide whether to perform the operation (adding a node, creating a connection, etc.), which is caused by this event.

The editor can trigger the following events:
1. nodecreate
1. groupcreate
1. connectioncreate
1. noderemove
1. groupremove
1. connectionremove
1. nodeselect
1. groupselect
1. change
1. load

```js
editor.eventListener.on('change', () => { // trigger after each of the first six events

});
```

First eight events can be prevented with `return false` statement. For example. you can prevent the addition of a node that already exists (for example, under the name "Entry point", which can be only one):

```js
editor.eventListener.on('nodecreate', (node) => { // trigger after each of the first six events
  var haveSomeNode = editor.nodes.some(item => item.name === node.name); /// check if there is already a node with that name
  return !haveSomeNode; // prevent the addition of a new node
});
```

By default `return true` is not needed.


