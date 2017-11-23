* [Structure](#structure)
* [BaseService](#baseservice)
  * [BaseSequelizeService](#basesequelizeservice)
  * [BaseCustomService](#basecustomservice)
* [Models](#models)
* [Hooks](#hooks)
* [Schema](#schema)
* [Interfaces](#interfaces)
* [App Decorations for Services](#app-decorations)
* [Querying](#querying)

# Structure
Example Structure (users service) of services directory.

``` javascript
src/
├── services/
|   └── adm/                                   -- Component
|   |   └── user/                              -- Service
|   |   |   └── user.filters.ts                -- (optional) Service Filters
|   |   |   └── user.hooks.ts                  -- (optional) Service Hooks
|   |   |   └── user.model.ts                  -- Service database Model
|   |   |   └── user.service.ts                -- Service Definition
|   |   └── index.ts                           -- Register all the services of the component
└── └── index.ts                               -- Register all the components
```
## Services by Component
* adm (Administration)
    * component
    * componentModel
    * model
    * role
    * roleComponent
    * user
    * userRole
* min (Ministry)
    * ministry
    * ministryLeader
    * ministryMember
    * ministryObjective
* pmm (People Management Module)
    * civilStatus
    * discipleship
    * family
    * familyRelationship
    * integrationLevel
    * lesson
    * member
    * occupation
    * person
    * personDiscipleship
* rte (Routes)
    * collaborator
    * harvest
    * route
    * visit

# BaseService<a name="baseservice"></a>
Main (abstract) class to define services. It's saved in the directory: *src/core/domain/services*.

The Service are defined in 3 layers:
* First Layer: BaseService, Root Class for Services
* Second Layer: Abstract Classes (inheriting from BaseService) for each kind of Service that can be configured.
* Third Layer: Service Class Inheriting from the Second Layer Classes.

## Constructor
* **params**
    * component: Component to which the service belongs.
    * app: Feathers Application

Five (including some abstracts) functions are called here to define the  schemas, hooks and filters (check [Functions](#functions))

Example:

``` javascript
let myService = new MyService('myComponent', app);
```

## Properties
* **app (readOnly):** Feathers application
* **component (readOnly):** Component to which the service belongs.
* **route:** Route of the service within the component
* **servicePath (readOnly):** Full service path (i.e. /component/route)
* **hooks (readOnly):** Feathers Hooks for the service (check [Feathers Hooks](https://docs.feathersjs.com/api/hooks.html))
* **filters (readOnly):** Feathers filters for the service (check [Feathers Filters](https://docs.feathersjs.com/api/events.html#event-filtering))
* **schemas (readOnly):** Objects schemas (for create and update) for validation (check [Feathers validateSchema Documentation](https://docs.feathersjs.com/api/hooks-common.html#validateschema)).

## Functions<a name="functions"></a>
### Public
* **createService**

Main function to configure the feathers service in the application (adding the hooks and filters). This Function is called on the [Application Services Configuration](configurations#services)

* **afterInit**

Abstract function to call after the service class is initialized (after the constructor call but before the createService call). Use this to ensure all the definitions of the service (for example ensure that all the models of all the services are loaded in the application).

### Protected
* **defineService (Abstract)**

Function to perform the respective configurations for each kind of BaseService classes (Second Layer classes).

Called in the **createService** function.

* **define (Abstract)**
    * returns
    ``` javascript
    {
        route: 'service/route'
    }
    ```
    
Function defined in the Service class (Third Layer classes) to specify the values of the service (check [BaseCustomService](#basesequelizeservice) or [BaseSequelizeService](#basecustomservice) to check the specific values that need to be returned for this function).

* **defineCreateSchema**
    * returns [ISchema](#interfaces-ischema)

Function to define the schema for validation in a POST request (check [Feathers validateSchema Documentation](https://docs.feathersjs.com/api/hooks-common.html#validateschema)).

* **defineUpdateSchema**
    * returns [ISchema](#interfaces-ischema)

Function to define the schema for validation in a PUT/PATCH request (check [Feathers validateSchema Documentation](https://docs.feathersjs.com/api/hooks-common.html#validateschema)).

* **defineHooks**
    * returns [IServiceHooks](#interfaces-iservicehooks)

Function to define the hooks of the service. If this function is not overridden, empty hooks are configured by default.

* **defineFilters**
    * returns Function (check [Feathers Filters](https://docs.feathersjs.com/api/events.html#event-filtering))

Function to define the filters of the service. If this function is not overridden, the filters are set to null.

### Private
* **getHooks**
    * returns [IServiceHooks](#interfaces-iservicehooks)

Internal function to add some predefined hooks (if they are not overridden), and returns the final hooks that are configured in the service.

## Sub Classes
### BaseSequelizeService<a name="basesequelizeservice"></a>

#### Constructor
* **params**
    * component: Component to which the service belongs.
    * app: Feathers Application

After calling the parent constructor it calls the **define()** function to the respective properties needed for a sequelize service (check Properties).

#### Properties
* **model (readOnly):** Model ([BaseModel](models#basemodel)) used to configure the respective CRUD operations of the service.
* **idField (Private):** Function to define what is the id field of the Model.

#### Functions
* **defineService**

Performs the respective co
nfigurations for a Feathers Sequelize Service (set the model, pagination, other and options).

* **define (Abstract)**
    * returns
    ``` javascript
    {
        route: 'service/route',
        model: <BaseModel>,
        [id]: 'idFieldName'
    }
    ```

### BaseCustomService<a name="basecustomservice"></a>
Abstract Class used when the service can't be configured through a simple Sequelize Service.
 
#### Constructor
* **params**
    * component: Component to which the service belongs.
    * app: Feathers Application

Calls the parent constructor.

#### Functions
* **defineService**

Performs the respective configurations for a Feathers Service. It searches for the specific feathers services methods: find, get, create, update, patch, remove, and setup (check [Feathers Service](https://docs.feathersjs.com/api/services.html)). **At least one of these methods must be defined in the subclass.**

* **define (Abstract)**
    * returns
    ``` javascript
    {
        route: 'service/route'
    }
    ```

# Models
A [model](models) is defined in a file in the directory of the service to which it is related. For a [BaseSequelizeService](#basesequelizeservice) the model must be added to the return object of the define function (check [BaseSequelizeService](#basesequelizeservice) functions). In case of a [BaseCustomService](#basecustomservice) the model (if the service has its own model) must be initialized in the constructor.

When a model ([sequelize model](models#getSequelizeModel)) from another service is needed it can be obtained trough the app.getModel method (check [models app decorations](models#app-decorations)). To ensure that the Model is already defined the call of the app.getModel must be done in the **afterInit** function.

# Hooks
Feathers Hooks that can be perform(before, after and error) in the service. Check [Feathers Hooks](https://docs.feathersjs.com/api/hooks.html) for more information.

The hooks are defined in a file in the directory of the service to which they are related and implement the [IServiceHooks](#interfaces-iservicehooks) interface. The hooks must be returned in the **defineHooks** function of the service to take effect in the service.

# Schemas
Schemas are used to validate the parameters that the service take, there are two schemas that must be defined in a service, the CreateSchema that can be defined in the **defineCreateSchema** function of the service and the UpdateSchema that can be defined in the **defineUpdateSchema**. Each one implements the [ISchema](#interfaces-ischema) interface.

Check the [Feathers validateSchema Documentation](https://docs.feathersjs.com/api/hooks-common.html#validateschema) and this [Tutorial](https://code.tutsplus.com/tutorials/validating-data-with-json-schema-part-1--cms-25343) for more information.

# Interfaces
Service Interfaces are defined in the file */src/core/domain/IService.ts*.

## Current interfaces
### IService<a name="interfaces-iservice"></a>
``` javascript
{
    find?: (param: any) => Promise<any>;
    get?: (id: any, params: any) => Promise<any>;
    create?: (data: any, params: any) => Promise<any>;
    update?: (id: any, data: any, params: any) => Promise<any>;
    patch?: (id: any, data: any, params: any) => Promise<any>;
    remove?: (id: any, params: any) => Promise<any>;
    setup?: (app: any, path: string) => Promise<any>;
}
```
### IServiceHooks<a name="interfaces-iservicehooks"></a>
``` javascript
{
	before?: IHook;
	after?: IHook;
	error?: IHook;
}
```

### IHook<a name="interfaces-ihook"></a>
``` javascript
{
    all?: Array<any>;
    find?: Array<any>;
    get?: Array<any>;
    create?: Array<any>;
    update?: Array<any>;
    patch?: Array<any>;
    remove?: Array<any>;
}
```

### ISchema<a name="interfaces-ischema"></a>
``` javascript
{
    id?: string;
    title?: string;
    description?: string;
    type: string;
    constant?: string;
    contains?: any;
    items?: Array<any>;
    additionalItems?: any;
    uniqueItems?: boolean;
    properties?: any;
    additionalProperties?: any;
    required?: Array<string>;
}
```

# App Decorations for Services<a name="app-decorations"></a>
App decorations for services are defined in the file */src/core/utils/globals/services.ts*. Each function defined in this file is added to the feathers application (app) for global use.

## Current Functions
### getService
* params
    * component - Component name to which the service belongs.
    * service - Service name to retrieve.
* returns [Feathers Service](https://docs.feathersjs.com/api/services.html)

# Querying
For [BaseSequelizeService](#basesequelizeservice) services the queries can be added in the before hook.
Example
```javascript
.
.
.
// Inside Before Hook Function
hook.params.sequelize = {
    attributes: [['person_id', 'id']],
    include: [{
        model: hook.app.getModel('Person'),
        as: 'information',
        attributes: { exclude: ['id'] }
    }],
    raw: false
};
.
.
```

Check [Feathers Sequelize Querying](https://docs.feathersjs.com/api/databases/sequelize.html#querying)