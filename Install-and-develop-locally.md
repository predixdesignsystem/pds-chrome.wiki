To run pds-chrome on your machine for development, you'll need to install it and a few other projects to simulate a ui-app-hub instance running in production.

# 1. Install prerequisites

Install the following on your machine before you continue in this guide:

* [node/npm](https://nodejs.org/en/)
* [bower](https://bower.io/)

# 2. Clone the pds-chrome repo and install dependencies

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

# 3. Clone and install dependencies for additional projects

AppHub is usually run in the cloud by deploying a ui-app-hub instance, supporting services, and 1 or more microapps that will be accessed through the AppHub instance. To develop locally, we need to simulate that environment. During development, we need the following services running:

* ui-app-hub on port 3000
* ui-config-service on port 3100
* ui-microapp on port 9000
* px-sample-app on port 9004

**Install ui-app-hub**

First, run the following commands in your shell to clone ui-app-hub and install its dependencies:

```
$ git clone https://github.build.ge.com/hubs/ui-app-hub.git
$ npm install
$ bower install
```

Add the local pds-chrome folder to ui-app-hub's bower_components folder by running bower link:

```
$ bower link pds-chrome
```

In ui-app-hub, replace `localconfig.json` file with the following:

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

