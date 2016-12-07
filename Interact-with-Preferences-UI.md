> This guide is for developers of Adobe Brackets’s extensions

With the 2.0.0 release of Adobe Brackets’s plugin PreferencesUI, it is introduced the functionality of integration of external plugin’s preferences directly in the edit form of Adobe Brakets’s preferences.

## How to add preferences in PreferencesUI

To add your own plug-in variables in the preference panel is extremely simple. Follow these simple steps.

### First step: creation of files preferences.json

Create "preferences.json" file in the root of your plugin:

![Create file](http://federicobagato.it/github/brackets-preferences-ui/prefUI-wiki-ext-pref-plugins.create-file.png)

### Second step: the structure of preferences file

First of all, in your preferences file, you need to specify the key of your plug-in with the following code:

```
{
    "extensionKey": {
        "label": "Extension name",
        "description": "Preferences file template",
        "type": "object",
        "initial": {},
        "keys": {}
    }
}
```

Afterwards, in the object “keys” you need to indicate the list of preferences. These ones will be key-value objects: the key will be the unique identification of your preference and the value will be an object that represents the typology of the preference.

Template of 'key-value' object:

```
"plugin-preference-key" : {
    "label” : "UI label",
    "description" : "A short description",
    "type" : "Value type",
    "initial" : "Default value"
}
```

The types supported are:
- [String](https://github.com/Fede91/brackets-preferences-ui/wiki/Interact-with-Preferences-UI#string-preference)
- [Number](https://github.com/Fede91/brackets-preferences-ui/wiki/Interact-with-Preferences-UI#numberic-preference)
- [Boolean](https://github.com/Fede91/brackets-preferences-ui/wiki/Interact-with-Preferences-UI#boolean-preference)

Extra types:
- [Array](https://github.com/Fede91/brackets-preferences-ui/wiki/Interact-with-Preferences-UI#array-preference)
- [Radio](https://github.com/Fede91/brackets-preferences-ui/wiki/Interact-with-Preferences-UI#radio-preference)
- [Object](https://github.com/Fede91/brackets-preferences-ui/wiki/Interact-with-Preferences-UI#object-preference)


#### String preference

To add a preference representing a string value, you need to create an object specifying the type "string":

```
...
"keys": {
    "extensionKey.pref-text-key" : {
        "label": "Simple label",
        "description": "A simple text input",
        "type": "string",
        "initial": ""
    }
}
...
```

Result:

![String type](http://federicobagato.it/github/brackets-preferences-ui/prefUI-wiki-ext-pref-plugins.pref-type-text.png)


#### Numberic preference

To add a preference representing a numeric value, you need to create an object specifying the type "number":

```
...
"keys": {
    "extensionKey.pref-numeric-key" : {
        "label": "Simple label",
        "description": "A simple numeric input",
        "type": "number",
        "initial": ""
    }
}
...
```

Result:

![Numeric type](http://federicobagato.it/github/brackets-preferences-ui/prefUI-wiki-ext-pref-plugins.pref-type-number.png)


#### Boolean preference

To add a preference representing a boolean value, you need to create an object specifying the type "boolean":

```
...
"keys": {
    "extensionKey.pref-boolean-key" : {
        "label": "Simple label",
        "description": "A simple boolean input",
        "type": "boolean",
         "initial": "true"
    }
}
...
```

Result:

![Numeric type](http://federicobagato.it/github/brackets-preferences-ui/prefUI-wiki-ext-pref-plugins.pref-type-bool.png)

### Extra types

#### Array preference

To add an input that accepts an array, you need to create an object specifying the type "array":

```
...
"keys": {
    "extensionKey.pref-array-key" : {
        "label": "Simple label",
        "description": "A simple array input",
        "type": "array",
        "initial": "['1', '2']"
	}
}
...
```

Result:

![Array type](http://federicobagato.it/github/brackets-preferences-ui/prefUI-wiki-ext-pref-plugins.pref-type-array.png)


#### "Radio" preference

To add a preference whose value must be within a limited domain, you can use the type "radio":

```
...
"keys": {
    "extensionKey.pref-array-key" : {
        "label": "Simple label",
        "description": "A simple radio input",
        "type": "radio",
        "initial":[
            {
                "label": "First",
                "value": "first",
                "isDefault": true
            },
            {
                "label": "Second",
                "value": "second",
                "isDefault": false
            }
        ]
    }
}
...
```

Result:

![Radio type](http://federicobagato.it/github/brackets-preferences-ui/prefUI-wiki-ext-pref-plugins.pref-type-radio.png)


#### "Object" preference

To add a preference representing a object value, you need to create an object specifying the type "object":

```
...
"keys": {
    "extensionKey.pref-array-key" : {
        "label": "Simple label",
	"description": "A simple object input",
	"type": "object",
	"initial": "{ 'key1': 'value1', 'key2': 2}"
    }
}
...
```

Result:

![Object type](http://federicobagato.it/github/brackets-preferences-ui/prefUI-wiki-ext-pref-plugins.pref-type-obj.png)


## Example of complete custom preferences file

```
{ 
    "pluginKey": {
        "label": "Template",
        "description": "Example of plugin preferences",
        "type": "object",
	"initial": {},
        "keys": {
            "pluginKey.simple-text" : {
                "label": "Simple text",
                "description": "A simple text input",
                "type": "string",
                "initial": ""
            },
            "pluginKey.simple-boolean" : {
                "label": "Simple boolean",
                "description": "A simple boolean input",
                "type": "boolean",
                "initial": true
            },
            "pluginKey.simple-radio" : {
                "label": "Simple Radio",
                "description" : "A simple radio input",
                "type" : "radio",
                "initial":[
                    { "label": "First", "value": "fist", "isDefault": true },
                    { "label": "Second", "value": "second", "isDefault": false }
                ]
            },
            "pluginKey.simple-number": {
                "label": "Simple Number",
                "description" : "A simple number input",
                "initial": "",
                "type" : "number"
            }
        }
    }
}
```

![Complete file](http://federicobagato.it/github/brackets-preferences-ui/prefUI-wiki-ext-pref-plugins.pref-template.png)
