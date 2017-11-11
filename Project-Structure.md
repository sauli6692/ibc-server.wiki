# Structure
* [config](#config)
* [dist*](#dist)
* [logs*](#logs)
* [public](#public)
* [scripts](#scripts)
* [src](#scr)
  * [core](#core)
    * [configurations](#configurations)
    * [domain](#domain)
    * [utils](#utils)
  * [hooks](#hooks)
  * [middleware](#middleware)
  * [services](#services)
  * [app.ts](#app-ts)
* [tasks](#tasks)
* [test](#test)

## config
Contains environment configurations.

default.js (Development)
``` javascript
{
  "host": "localhost",
  "port": 3030,
  "public": "../public/",
  "buildPath": "dist",
  "rootSrc": "src",
  "paginate": {
    "default": 10,
    "max": 50
  },
  "authentication": {
    "secret": "3cb29390219b09f63094842f4750ab42721bac6d3df17ef39108d3ddd8186c7beda2c15a67b153d84b6d54edfb47b67e00812e0c3e2f6faa241093ba3ae184b95e79e0e4b11019d6f825f309757b17b2b3d6f0f3de31c9b5876f8315a59ace47358ecd42a467ea98fbfa0be9294c2ae57a2b383bc1eb061c4c04d42360951e46efaf6639b4ebc66bc38ba43b54b7fb7cd9ac168fa120b489f939f4eaebfddf3e4488f31fe4eaa2e2266e1e48177b557b5a3d5ba83729572eb656ab57e89465c0b8013764aa30c0be53aa13f215c9fc0fe827230e169ea46592004fee11db7c1d6490e006341414b9d5a875c5fc8acea4c7c190877e95b4fb0284a25f44c2d476",
    "strategies": [
      "jwt",
      "local"
    ],
    "path": "/authentication",
    "service": "adm/users",
    "jwt": {
      "header": {
        "type": "access"
      },
      "audience": "https://yourdomain.com",
      "subject": "anonymous",
      "issuer": "feathers",
      "algorithm": "HS256",
      "expiresIn": "1d"
    },
    "local": {
      "entity": "user",
      "usernameField": "username",
      "passwordField": "password"
    }
  },
  "db": {
    "dialect": "mysql",
    "connectionString": "mysql://root:asd.123@localhost:3306/ibc",
    "logging": true,
    "define": {
      "freezeTableName": true,
      "timestamps": false
    }
  },
  "logger": {
    "fileLevel": "debug",
    "consoleLevel": "debug",
    "directory": "logs"
  }
}
```
production.js
``` javascript
{
  "host": "inventory-server-app.feathersjs.com",
  "port": "PORT"
}
```

## dist*
src Build folder (not tracked by git)

## logs*
Logs folder (not tracked be git)

## public
Folder for public files (index.html, favicon.ico)

## scripts
Folder for needed scripts to run. Actual Scripts:
  * DDL.sql

## src
Main source folder

### core
Core functionalities.

#### configuration
Feathers configurations (see [Configurations](configurations)).

#### domain
Classes used in all the application.
  * http - Contains classes and interfaces related to http.
  * models - Contains classes and interfaces for models definition and manipulation (see [Models](models))
  * services - Contains classes and interfaces for services definitions (see [Services](services))

#### utils
Contains utilities services.
  * globals - Contains services that can be use from feathers app (see [App Decorations](configurations#app-decorations))
  * logger - Wiston configuration for logging.

### hooks
Global hooks definitions (see https://docs.feathersjs.com/api/hooks.html)
 * logger - Hook for logging after a service is call.

### middleware
Global middlewares called after each request.

### services
Contains all the API services divided by component (for further information check [Services](services))

### apt.ts<a name="app-ts"></a>
Main file containing all the feathers settings (configurations, services, hooks, feathers plugins, etc.).

## tasks
Gulp tasks for building separate by file.
  * index - Add each task that needs to be run by gulp.
   ``` javascript
   {
     compile: require('./compile'),
     tslint: require('./tslint')
   }
   ```
  * compile - Typescript compilation.
  * tslint - Typescript linter.

## test
Application tests folder (for further information check [Tests](tests))