> This guide is intended for Adobe Brackets's extensions developers

Since the release 2.0.0 of the plugin Brackets PreferencesUI was introduced the integration capabilities of external plugins preferences directly in the edit form of the Adobe Brackets preferences.

## How to add own preferences in PreferencesUI

Add the variables of its plugins in the preferences panel is extremely simple. Follow this simple steps.

### First step: creation of files preferences.json

Create "preferences.json" file in the root of your plugin:

![](http://federicobagato.it/github/brackets-preferences-ui/prefUI-wiki-ext-pref-plugins.create-file.png)

### Second step: the structure of preferences file

First of all, in your preferences file, you must specify your plugin key with the following code:

``
{
    "extensionKey": {
        "label": "Extension name",
        "description": "Preferences file template",
        "type": "object",
        "initial": {},
        "keys": {}
    }
}
``
----
``
    {
        row 2
    }
``


Later, inside the object "keys" must indicate the list of your preferences. These will be 'key-value' objects: the key is the unique identifier of your preference and the value will be an object representing the nature of value.

Frame of 'key-value' object:

`"plugin-pref-key" : {`
`    "label” : "UI label",`
`    "description" : "Una piccola descrizione del valore",`
`    "type" : "Tipo del valore",`
`    "initial" : "Valore iniziale di default"`
`}`
