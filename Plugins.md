## Plugin Structure

The basic entry point for any plugin is through [`defineOption`](http://prosemirror.net/ref.html#defineOption). The callback function supplied will be used for enabling or disabling.

Here's an example from the built in menuBar:

```
defineOption("menuBar", false, function(pm, value) {
  if (pm.mod.menuBar) pm.mod.menuBar.detach()
  pm.mod.menuBar = value ? new MenuBar(pm, value) : null
})
```

Any state is generally maintained in `pm.mod.your_plugin`

Feel free to use https://github.com/mattberkowitz/prosemirror-plugin-base as a starting template. It includes a basic framework and the same tooling that ships with ProseMirror to test/demo against.

## List of Plugins
- Find and Replace - find, find all, replace, replace all functionality. ([npm: prosemirror-find-replace](https://www.npmjs.com/package/prosemirror-find-replace)) ([github](https://github.com/mattberkowitz/prosemirror-find-replace))