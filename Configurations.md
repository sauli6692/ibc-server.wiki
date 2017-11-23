* [App Decorations](#app-decorations)
* [Authentication](#authentication)
* [Sequelize](#sequelize)
* [Services](#services)

# App Decorations<a name="app-decorations"></a>
Adds to the Feathers app the functions of the **/src/core/utils/globals** (Check [Services](services#app-decorations) and [Models](models#app-decorations) app decorations for more information.)
Example
``` javascript
import { ServiceUtils } from '../utils/globals';
.
.
.
app.getService = ServiceUtils.getService(app);
.
.
```
# Authentication
Feathers Authentication configuration using feathers plugins (authentication, jwt and local) and add the before hooks for authentication service. (Check [Feathers Authentication](https://docs.feathersjs.com/api/authentication/server.html)) 

# Sequelize
Initialize sequelize Client with the respective app configuration (check [Config from Project Structure](project-structure#config)) and adds it as the sequelizeClient property to the Feathers app (can be call with **app.get('sequelizeClient')**).

Also it configures the models Associations after the models are initialized and finally it does a sync (sequelize.sync()) to the database.

Check [Feathers Sequelize](https://github.com/feathersjs-ecosystem/feathers-sequelize) for more information.

# Services
First initializes the services ([BaseService](services#baseservice) classes) by component and after that it calls the **afterInit** function of each service and than creates the Feathers service in the application (runs [createService()](services#methods) function) 