Assets allow you to change the appearance of the editor and add some behavior (for example, in the second view, only connected sockets are filled in)

| [Default](https://github.com/Ni55aN/D3-Node-Editor/tree/master/assets/default) |[UE4](https://github.com/Ni55aN/D3-Node-Editor/tree/master/assets/UE4) | [Blender](https://github.com/Ni55aN/D3-Node-Editor/tree/master/assets/blender) |
| ------------- | ----------- | -------- |
| [![default](https://user-images.githubusercontent.com/8259641/31309345-974fc73e-ab8d-11e7-829e-45140a238801.png)](https://user-images.githubusercontent.com/8259641/31309345-974fc73e-ab8d-11e7-829e-45140a238801.png)      | [![ue4](https://user-images.githubusercontent.com/8259641/29428653-a20caf4e-8396-11e7-8c2b-4f247a2d7738.png)](https://user-images.githubusercontent.com/8259641/29428653-a20caf4e-8396-11e7-8c2b-4f247a2d7738.png) | [![blender](https://user-images.githubusercontent.com/8259641/29416808-f00fba5a-836f-11e7-874b-bb740b2c5035.png)](https://user-images.githubusercontent.com/8259641/29416808-f00fba5a-836f-11e7-874b-bb740b2c5035.png) |

Templates and styles are written using the [Pug](https://pugjs.org/api/getting-started.html) and [SASS](http://sass-lang.com/) preprocessors. Templates are rendered using [Angular light](http://angularlight.org/)

### Create for yourself:
You can create your own assets, adhering to the structure as in Default. It must contain next files:
- `menu.pug` - template for context menu.
- `view.pug` - template for editor. Specifies the display of groups, nodes, sockets, controls, and connections.
- `style.sass` - styles for both templates.

Put the files in a folder inside [/assets](https://github.com/Ni55aN/D3-Node-Editor/tree/master/assets) and run build script. 

```bash
npm run build-assets --target=folderName
```
If you think that assets may be of interest to other users, you can make a pull request
