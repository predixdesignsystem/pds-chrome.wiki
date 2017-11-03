To run pds-chrome on your machine for development, you'll need to install it and a few other projects to simulate a ui-app-hub instance running in production.

# 1. Install prerequisites

Install the following on your machine before you continue in this guide:

* [node/npm](https://nodejs.org/en/)
* [bower](https://bower.io/)

# 2. Setup pds-chrome

Run the following commands in your shell to clone pds-chrome and install its dependencies:

```
$ git clone https://github.com/predixdesignsystem/pds-chrome.git && cd pds-chrome
$ npm install
$ bower install
```

Next, add pds-chrome to our local bower registry so we can use it in ui-app-hub:

```
$ bower link
```

# 3. Setup AppHub services

AppHub is usually run in the cloud by deploying a ui-app-hub instance, supporting services, and 1 or more microapps that will be accessed through the AppHub instance. To develop locally, we need to simulate that environment. During development, we need the following services running:

* ui-app-hub on port 3000
* ui-config-service on port 3100
* ui-microapp on port 9000
* px-sample-app on port 9004

### Install ui-app-hub

First, run the following commands in your shell to clone ui-app-hub and install its dependencies:

```
$ git clone https://github.build.ge.com/hubs/ui-app-hub.git && cd ui-app-hub
$ npm install
$ bower install
```

Link the local pds-chrome folder to ui-app-hub's bower_components directory by running the following command in the ui-app-hub folder:

```
$ bower link pds-chrome
```

In the ui-app-hub folder, replace `localconfig.json` file with the following:

```
{
  "tenant": {
    "tenancyMode": "single",
    "singleTenant" : {
      "id": "local-single-tenant-mode",
      "uaaServer": "https://dd8418b1-b93e-4e88-be62-172b2020ebf0.predix-uaa.run.asv-pr.ice.predix.io",
      "uaaClientId": "sessionproxy",
      "uaaClientSecret": "blahblah",
      "configServiceHost": "http://localhost:3100",
      "route": "localhost",
      "contextPath": "",
      "serverURL": "http://localhost:3000",
      "customHeader": {
        "foo":"bar",
        "Cache-Control": "public, max-age=1209600"
      }
    },
    "hubConfigService": "http://localhost:3100",
    "searchPath": ""
  }
}
```

Finally, start the service: 

```
$ npm run start
```

### Install ui-config-service

First, run the following commands in your shell to clone ui-config-service and install its dependencies:

```
$ git clone https://github.build.ge.com/hubs/ui-config-service.git && cd ui-config-service
$ npm install
$ bower install
```

In the ui-config-service folder, replace `localconfig.json` file with the following:

```
{
  "tenant": {
    "tenancyMode": "single",
    "singleTenant" : {
      "id": "local-single-tenant-mode",
      "uaaServer": "https://dd8418b1-b93e-4e88-be62-172b2020ebf0.predix-uaa.run.asv-pr.ice.predix.io",
      "uaaClientId": "sessionproxy",
      "uaaClientSecret": "blahblah",
      "configServiceHost": "http://localhost:3100",
      "route": "localhost",
      "contextPath": "",
      "serverURL": "http://localhost:3000",
      "customHeader": {
        "foo":"bar",
        "Cache-Control": "public, max-age=1209600"
      }
    },
    "hubConfigService": "http://localhost:3100",
    "searchPath": "/tenant"
  },
  "config": {
    "name": "PDS AppHub Demo",
    "user": {
      "name": "Edison1879",
      "firstName": "Thomas",
      "lastName": "Edison",
      "picture": "/ui-hub-assets/images/avatar.jpg"
    },
    "preferences": {
      "preferredLocale" : "en"
    },
    "theme": {
      "baseUri": "http://localhost:3000/ui-hub-assets/bower_components/pds-chrome",
      "main": "views/main.handlebars",
      "error" : "views/error_chromeful.handlebars",
      "errorChromeless" : "views/error_chromeless.handlebars",
      "options": {}
    },
    "apps": [
      {
        "id":"local",
        "host":"http://localhost:9000",
        "path":"/local",
        "template":"/index.html",
        "default": true,
        "items": [
          {
            "id": "local",
            "label": "Dashboards",
            "icon": "px-fea:dashboard",
            "path": "/local/#/",
            "items": [
              {
                "label": "Service Dashboard",
                "id": "local.dashboards",
                "path": "/local/#/subnav1"
              },
              {
                "label": "User Dashboard",
                "id": "local.dashboards",
                "path": "/local/#/subnav2"
              }
            ]
          }
        ]
      },
      {
        "id": "analytics",
        "location": "main",
        "host": "http://localhost:9004",
        "path": "/analytics",
        "template": "/index.html",
        "items": [
          {
            "id": "analytics",
            "label": "Analytics",
            "icon": "px-fea:analytics",
            "path": "/analytics/#/",
            "items": [
              {
                "label": "Dashboard",
                "id": "analytics.dashboard",
                "path": "/analytics/#/dashboard"
              },
              {
                "label": "Tabs",
                "id": "analytics.dashboards",
                "path": "/analytics/#/tabs"
              },
              {
                "label": "Inbox",
                "id": "analytics.dashboards",
                "path": "/analytics/#/inbox"
              }
            ]
          }
        ]
      },
      {
        "id":"user",
        "location": "profile",
        "host":"http://localhost:9001",
        "path":"/user",
        "template":"/index.html",
        "navService":"/nav"
      },
      {
        "id":"settings",
        "location": "settings",
        "host":"http://localhost:9002",
        "path":"/settings",
        "template":"/index.html",
        "navService":"/nav"
      }
    ]
  }
}
```

Finally, start the service: 

```
$ PORT=3100 npm run start # port 3100 must be free
```

### Install ui-microapp

First, run the following commands in your shell to clone ui-microapp and install its dependencies:

```
$ git clone https://github.build.ge.com/hubs/ui-microapp.git && cd ui-microapp
$ npm install
$ bower install
```

Then start the service:

```
$ npm run start
```

### Install px-sample-microapp


First, run the following commands in your shell to clone px-sample-microapp install its dependencies:

```
$ git clone https://github.build.ge.com/212584602/px-sample-microapp.git && cd px-sample-microapp
$ npm install
$ bower install
```

Then start the service:

```
$ npm run start
```

### Start developing

You should now have the following services running:

* ui-app-hub on port 3000
* ui-config-service on port 3100
* ui-microapp on port 9000
* px-sample-app on port 9004

Open http://localhost:3000/ in your browser. Use the username/password combo "demo/demo" to authenticate.

When you change files in pds-chrome during development just refresh the page to see the result. The new code should be available immediately.

If you make any changes to the ui-config-service configuration, you'll need to log out and log back in. Open http://localhost:3000/logout in your browser to log out then open http://localhost:3000/ to log back in.