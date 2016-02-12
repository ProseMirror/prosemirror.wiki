## Plugin Structure

The basic entry point for any plugin is through [`defineOption`](http://prosemirror.net/ref.html#defineOption). The callback function supplied will be used for enabling or disabling.

Here's an example from the built in menuBar:

```
defineOption("menuBar", false, function(pm, value) {
  if (pm.mod.menuBar) pm.mod.menuBar.detach()
  pm.mod.menuBar = value ? new MenuBar(pm, value) : null
})
```

Any state or exposed methods are generally maintained in `pm.mod.your_plugin`

The plugin can be enabled in a ProseMirror instance by importing the plugin library and including the option in the ProseMirror constructor's option parameter

```
include { ProseMirror } from "prosemirror"
include "prosemirror-plugin"

let pm = new ProseMirror({
  place: document.querySelector("#target"),
  menuBar: true
})
```

Alternately, if you want the plugin to run without a parameter you can use the defineOption form

```
defineOption("name", true, function(pm, old, new, init){ }, true)
```

Feel free to use https://github.com/mattberkowitz/prosemirror-plugin-base as a starting template. It includes a basic framework and the same tooling that ships with ProseMirror to test/demo against.

## List of Plugins
- Find and Replace - find, find all, replace, replace all functionality. (prosemirror-find-replace on [npm](https://www.npmjs.com/package/prosemirror-find-replace)) ([github](https://github.com/mattberkowitz/prosemirror-find-replace))