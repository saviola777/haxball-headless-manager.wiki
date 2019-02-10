# <a name="writing"></a> Writing & publishing plugins

To turn a regular headless script into an HHM plugin, nothing has to be changed
unless

* the script requires the room to be up and running at load time; it is best to not run any code at load time that is not wrapped in an event handler,
* the script uses custom intervals to execute logic (these can be turned into room event handlers using the `sav/cron` plugin),
* the script uses ES6 destructuring with default values like `function({ param = 'default' } = { param: 'something else' })`, since this is currently not [supported](https://github.com/arrizalamin/js-function-reflector/issues/17) by the library which is used to inject metadata parameters into event handlers
    
The HHM provides a `HBInit()` function which returns a room instance just as you
would expect, parameters to this function are ignored.


## HHM room functions

In addition to the native room API, the HHM provides the following functions:

* `getPluginManager()`: Returns the plugin manager, see below
* `getPlugin(pluginName)`: Can be used to access the room objects of
    other plugins, making it possible to use their features
* `getPluginConfig()`: Returns the configuration object of this plugin (i.e.
    `room.pluginSpec.config`)
* `getPluginSpec()`: Returns the plugin specification of this plugin (i.e.
    `room.pluginSpec`)
* `hasPlugin(pluginName)`: Returns whether a plugin with the given name is
    loaded (might be disabled though)
* `getHandlerNames()`: Returns the handler names of this plugin
* `getPropertyNames()`: Returns the property names of this plugin
* `isEnabled()`: Returns whether this plugin is enabled
* `triggerEvent(event, ...args)`: Allows triggering events globally. Use the
    handler name without the `on` for the event. Calling event handlers on the
    room instance instead will only trigger the event handlers of your plugin

## HHM plugin manager functions

* `addRepository(url, prefix)`: Adds a new plugin repository. Useful if you want
    to make sure your plugin dependencies can be loaded
* `getHandlerNames()`: Returns a list of all known handler names (of enabled
    plugins)
* `getPluginLoader()`: Returns the plugin loader
* `getRoomManager()`: Returns the trapped room manager

## Event handlers

Event handlers can be defined as usual, using e.g.

```javascript
room.onPlayerChat = (player, message) => { … }
```

But for convenience it is also possible to use arrays (or objects) of handlers
if you need several handlers for an event in your plugin (execution in order of
definition):

```javascript
room.onPlayerChat = [
    (player, message) => { /* handler #1 */ },
    (player, message) => { /* handler #2 */ },
];

// or as an object, property names can be chosen freely
room.onPlayerChat = {
    handler1: (player, message) => { … },
    handler2: (player, message) => { … },
};
```

This also works recursively for nested arrays / objects.

## Custom events

* `onLoad`: Triggered once for each plugin after all of its dependencies have
    been loaded
* `onDisable`: Triggered before a plugin is disabled
* `onEnable`: Triggered before a plugin is enabled

## The plugin specification

The plugin specification is where the real power of the HHM lies: it allows
specifying dependencies, execution orders, default configuration and more. It
is, however, entirely optional. Here's an example:

```javascript
let room = HBInit();

room.pluginSpec = {
  name: `aut/plugin-name`,
  author: `author`,
  version: `1.0.0`,
  config: {
    param1: `value`,
  },
  dependencies: [`aut/otherPlugin1`],
  order: {
    'onPlayerChat': {
      'before': [`aut/otherPlugin1`, `aut/otherPlugin2`],
      'after': [`aut/otherPlugin3`],
    }
  },
  incompatible_with: [`aut/otherPlugin4`],
}
```

* `name`:  The name can be anything, `aut/plugin-name` is just a useful convention
    to avoid name clashes.
* `author`: Entirely optional, will be displayed in the UI.
* `version`: Entirely optional for the moment, will be displayed in the UI. Must
    be a `String`.
* `config`: This should contain the default configuration of your plugin. These
    values may be changed at runtime, so make sure to either always take the
    current value or take a copy of the configuration at a certain point (and
    clearly document the behavior either way).
* `dependencies`: A list of plugin names that your plugin depends on. Note
    that it is possible to check for the availability of plugins at runtime
    (and even try to load additional plugins), so please do not include optional
    dependencies here.
* `order`: This object allows you to specify the execution order of handlers for
    your plugin in relation to others. Try to add entries only where it is
    really necessary, to avoid situations where no order can be established. See
    the example above for the structure, there is one entry for each handler,
    which can have the properties `before` and `after` holding a list of plugin
    names whose corresponding handler will be executed after (for `before`) or
    before (for `after`) this plugin's. For the example above, it can be read as
    `onPlayerChat of this plugin is to be executed before 'author/otherPlugin1'
    and 'author/otherPlugin2', and after 'author/otherPlugin3'`.
* `incompatible_with`: A list of plugin names that cannot be loaded at the same
    time as this plugin.
 

## Interacting with other plugins

There are two major ways of interacting with other plugins:

* Accessing their room instance using `room.getPlugin('author/otherplugin')`,
    which allows triggering that plugin's event handlers, accessing functions
    provided by that plugin and even modifying or extending that plugin (you
    should probably not do that)
* Triggering events globally using `room.triggerEvent`,
    e.g. `room.triggerEvent('CustomEvent', eventData)`


## Interacting with the HHM system

Several components for the HHM system are exposed globally:

* `HHM.log`: HHM logger ([loglevel](https://github.com/pimterry/loglevel)),
    which gives you a way to log to the dev console. In most cases, you should
    use `room.log` though, which is a wrapper automatically adding the plugin
    name.
* `HHM.config`: Contains the HHM config as described above.
* `HHM.manager`: Contains the HHM itself, can be used outside of plugins to
    access the manager, the room etc.
* `HHM.ui`: main UI component of the HHM.
* `HHM.deferreds`: Contains global jQuery
  [deferred objects](https://api.jquery.com/category/deferred-object/) which
  allow executing code after e.g. the manager has been loaded or the room link
  is available outside of plugins.

## Publishing your plugins

There are several ways to publish your plugin:

* You can add it to this repository by cloning it, adding your plugin under
    `plugins/author/pluginName` and creating a
    [pull request](https://help.github.com/articles/creating-a-pull-request/)
* You can upload it into your own repository (which can be a proper directory
    structure to load plugins from, or e.g. a PHP script serving the plugins);
    take note that such a repository has to accessible through SSL and has to
    have proper CORS headers ([PHP](https://enable-cors.org/server_php.html),
    [Nginx](https://enable-cors.org/server_nginx.html)) set
* You can just offer the file or code for download and the user can then
    copy & paste the plugin into the web interface

Let me know if you need help setting up your own repository.
