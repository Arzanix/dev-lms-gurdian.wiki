# EMBED WIZARD

This guide should give you a rough idea on how to use LMS Guardian's extensive Embed Wizard using JSON,

Short example:
```json
{
  "description": "Hey {user}! Welcome to LMS GUARDIANS official discord server.",
  "author": {
    "name": "Welcome {user}",
    "icon_url": "{avatar}"
  },
  "color": 53480,
  "footer": {
    "text": "Total Members Now : {guild.users.count}"
  },
  "thumbnail": "{avatar}"
}
```


Demo JSON Code
```json 
{
  "title": "Title Text",
  "description": "Description Text",
  "author": {
    "name": "Author",
    "icon_url": "https://i.imgur.com/dQ04JAj.png"
  },
  "color": 53380,
  "footer": {
    "text": "Footer Text",
    "icon_url": "https://i.imgur.com/dQ04JAj.png"
  },
  "thumbnail": "https://i.imgur.com/dQ04JAj.png",
  "image": "https://i.imgur.com/dQ04JAj.png",
  "fields": [
    {
      "name": "Field Header",
      "value": "Field Value",
      "inline": true
    }
  ]
}
```