# Introduction to configuring Apphub

You can configure AppHub to use a different theme by setting the `theme` option in your AppHub instance's configuration. You can read more about all the AppHub configuration options available [on the AppHub wiki](https://github.build.ge.com/hubs/ui-app-hub/wiki/2.4-AppHub-Configurations).

# Configuring AppHub to use pds-chrome

To use pds-chrome, you'll need to add a `theme` object to your AppHub configuration (usually found in ui-config-service or ui-app-hub localconfig.json files if you're developing locally):

```
{
  "name":"AppHub Demo",
  ...
  "theme": {
    "baseUri": "http://ui-app-hub-host.com/ui-hub-assets/bower_components/pds-chrome",
    "main": "build/es6/views/main.handlebars",
    "error" : "build/es6/views/error_chromeful.handlebars",
    "errorChromeless" : "build/es6/views/error_chromeless.handlebars",
    "options": {}
  },
}
```

The following theme options should be set:

* `baseUri` - This should be the URL of your AppHub instance followed by the path to the pds-chrome directory. pds-chrome must be installed as a bower dependency for this AppHub instance.
* `main`, `error`, `errorChromeless` - These are the paths to each pds-chrome theme template AppHub will load when responding to requests from your users. See the **Choosing a pds-chrome build** section below for more information.
* `options` - A set of configuration options that AppHub will pass to the pds-chrome theme to change the way it is redenred. See the **Configuring pds-chrome with theme options** section below for more information.