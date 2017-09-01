>### Before you start
>To utilize this service you will need to register with Hotjar, which can be done [here](https://www.hotjar.com/)

# Installing the Service
Download the latest release from the releases page into your Web Packages folder in Servoy. You can do this by right clicking on Web Packages and selecting "Import zip web package" option and select the recently downloaded zip package from github

# Example Usage
In your code, preferably in an `onSolutionOpen` method, you can use the following code to initialize the Hotjar service

```Javascript
function onSolutionOpen(arg, queryParams) {
  // Init HotJar Service
  plugins.hotjarservicesHotjar.init(000000);
}
```

This code initialize the Hotjar service with Hotjar ID `000000`

# API Documentation
## Method Summary
### init
Initialize the Hotjar Service
#### Params
|Type|Name|Summary|Required|
| ---|:--:|:-----:|:------:|
|Number|hotjarID|Hotjar ID number provided when website is registered|Required|