Addons are located inside the `addons` folder. Each addon is inside its own folder as well.
In order to tell the addon loader how the addon plans to work, addons use a standard `addon.json` file located at the root of the addon's folder.  


# Required properties

## name (string)
The name of the addon. Don't make it too long.  
Try to make a descriptive name, avoid words like "Scratch", "tool", "feature".

## description (string)
The description of the addons. Any credits and attributions also belong here.  
For consistency, descriptions **must** end with a dot. Attributions or credits belong to the end of the description, in this format: `By [username].`

## tags (array)
Tags which are used for filtering and badges on the Scratch Addons settings page.  
One of these is **required**:  `"community"`, `"editor"`.  
If it's a theme, add `"theme"`.  
More possible values as of August 24th: `"beta"`, `"recommended"`.

# Request permissions (optional)

You can specify permissions by providing a `permissions` array.  
Possible items: `"notifications"`, `"badge"`  


# Declare persistent scripts (optional)

You can add persistent scripts by providing a `persistent_scripts` array conformed of JS files (e.g. `["example.js"]`).


# Declare userscripts (optional)

You can add userscripts by providing a `"userscripts"` array.  
Unlike persistent scripts, this is an array of objects, not strings.  
Each object must specify the url to the userscript through the `"url"` property, and provide an array of URL matches.  
### Example:
```json
"userscripts": [
  {
    "url": "userscript.js",
    "matches": ["https://scratch.mit.edu/*"]
  },
  {
    "url": "second_userscript.js",
    "matches": ["https://scratch.mit.edu/", "https://scratch.mit.edu/users/*"]
  }
]
```


# Declare userstyles (optional)

Similarly to userscripts, you can specify a `"userstyles"` array.  
Each object must specify the url to the stylesheet through the `"url"` property, and provide an array of URL matches.  
### Example:
```json
"userstyles": [
  {
    "url": "styles.css",
    "matches": ["https://scratch.mit.edu/*"]
  },
  {
    "url": "second_userscript.js",
    "matches": ["https://scratch.mit.edu/", "https://scratch.mit.edu/users/*"]
  },
]
```

## Userscripts and userstyles: `setting_match`
You can provide a `setting_match` object that will result in your userscript/userstyle only running if the specified option is set to the specified value.  
Example:  
```json
"userstyles": [
  {
    "url": "dark-editor.css",
    "matches": ["https://scratch.mit.edu/projects/*"],
    "setting_match": {
      "setting_id": "selectedMode",
      "setting_value": "Dark editor"
    }
  },
  {
    "url": "3dark.css",
    "matches": ["https://scratch.mit.edu/projects/*"],
    "setting_match": {
      "setting_id": "use3Dark",
      "setting_value": true
    }
  }
]
```


# Declare options/settings (optional)

Options allow the addon's users to specify settings in Scratch Addons' settings panel. Inside your persistent scripts and userscripts, you can then access those settings with the `addon.settings` API.  
Specify an `options` property and provide an array of option objects.
### Option object properties (all required)
`"name"`: the user visible text for the option.   
`"id"`: an identifier to get the user specified value from your code.  
`"type"`: either `"boolean"` (a checkbox), `"positive_integer"` (an input box that only allows 0, and above), `"string"` (up to 100 chars) 
or `"select"` (see `"potential_values"`).  
`"default"`: the default value for the option. A boolean, string or number, depending on the specified type.  
`"potential_values"`: for `"select"` type only. Array of strings.
### Example:
```json
"options": [
  {
    "name": "Send notifications",
    "id": "send_notifications",
    "type": "boolean",
    "default": false
  },
  {
    "name": "Notification close delay in seconds",
    "id": "close_delay",
    "type": "positive_integer",
    "default": 5
  }
  ],
```

# Credits (optional)

You can provide a `credits` array of objects. This attribution is shown in the extension settings.  
These objects must have a `"name"` attribute set to a string, and they can have a `"link"` attribute with a URL value.  
Example:  
```json
"credits": [
  {
    "name": "Maximouse",
    "link": "https://github.com/mxmou/customize-scratch#watch-youtube-videos-on-scratch-in-full-screen"
  }
]
```

# Specify if the addon should be enabled by default (optional)

You can provide the `"enabled_by_default"` property and set it to `true`. Its default value is `false`.  
Keep in mind, few addons will be enabled by default. If you want your addon to be enabled by default, please open a discussion issue.