# Introduction to configuring Apphub

You can configure AppHub to use a different theme by setting the `theme` option in your AppHub instance's configuration. You can read more about all the AppHub configuration options available [on the AppHub wiki](https://github.build.ge.com/hubs/ui-app-hub/wiki/2.4-AppHub-Configurations).

# Configuring AppHub to use pds-chrome

To use pds-chrome, you'll need to add a `theme` object to your AppHub configuration (usually found in ui-config-service or ui-app-hub localconfig.json files if you're developing locally):

```
{
  "name": "AppHub Demo",
  ...
  "theme": {
    "baseUri": "http://ui-app-hub-host.com/ui-hub-assets/bower_components/pds-chrome",
    "main": "build/es6/views/main.handlebars",
    "error": "build/es6/views/error_chromeful.handlebars",
    "errorChromeless": "build/es6/views/error_chromeless.handlebars",
    "options": {}
  }
}
```

The following theme options should be set:

* `baseUri` - This should be the URL of your AppHub instance followed by the path to the pds-chrome directory. pds-chrome must be installed as a bower dependency for this AppHub instance.
* `main`, `error`, `errorChromeless` - These are the paths to each pds-chrome theme template AppHub will load when responding to requests from your users. See the **Choosing a pds-chrome build** section below for more information.
* `options` - (Optional) A set of configuration options that AppHub will pass to the pds-chrome theme to change the way it is redenred. See the **Configuring pds-chrome with theme options** section below for more information.

### Choosing a pds-chrome build

pds-chrome has 2 build types developers can choose from:

**ES6:** This build is bundled, optimized, and includes ES6 JavaScript. Development teams that only support modern browsers can opt to load this build and will see the best performance. 

Use the following theme template paths in your configuration to get this build:

```
{
  "name": "AppHub Demo",
  ...
  "theme": {
    ...
    "main": "build/es6/views/main.handlebars",
    "error": "build/es6/views/error_chromeful.handlebars",
    "errorChromeless": "build/es6/views/error_chromeless.handlebars"
  }
}
```

**ES5:** This build is bundled, optimized, and all JavaScript is transpiled to ES5. Development teams supporting older browsers that do not include all ES6 features should choose this option.

Use the following theme template paths in your configuration to get this build:

```
{
  "name": "AppHub Demo",
  ...
  "theme": {
    ...
    "main": "build/es5/views/main.handlebars",
    "error": "build/es5/views/error_chromeful.handlebars",
    "errorChromeless": "build/es5/views/error_chromeless.handlebars"
  }
}
```

### Configuring pds-chrome with theme options

The look and feel of the pds-chrome theme can be configured through the theme configuration `options` object. Configurations are global across an ui-app-hub instance, and can't be changed for each micro app.

The following `options` can be sent:

* `brandingBar: Object`
  * `disabled: boolean = false` | Hides the branding bar
  * `hideLogo: boolean = false` | Hides the logo next to the app name
  * `hideAttribution: boolean = false` | Hides the 'Powered by Predix' text and logo

For example, to hide the logo and attribution from the theme branding bar set the following options in your configuration:

```
{
  "name": "AppHub Demo",
  ...
  "theme": {
    ...
    "options": {
      "brandingBar": {
        "hideLogo": true,
        "hideAttribution": true
      }
    }
  }
}
```