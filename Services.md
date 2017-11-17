* [Structure](#structure)
* [BaseService](#baseservice)
  * [BaseSequelizeService](#basesequelizeservice)
  * [BaseCustomService](#basecustomservice)
* [Models](#models)
* [Hooks](#hooks)
* [Schema](#schema)
* [Interfaces](#interfaces)
* [App Decorations for Services](#app-decorations)

# Structure
Example Structure (users service) of services directory.

``` javascript
src/
├── services/
|   └── adm/                                   -- Component
|   |   └── user/                              -- Service
|   |   |   └── user.filters.ts                -- (optional) Service filters (check #feathers-services)
|   |   |   └── user.hooks.ts                  -- (optional) Service [Hooks](#hooks) 
|   |   |   └── user.model.ts                  -- Service database [model](#models)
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