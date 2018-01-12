* [How does it work?](#how-does-it-work)
* [BaseModel class](#basemodel)
	* [Properties](#basemodel-properties)
	* [Methods](#basemodel-methods)
	* [Fields](#basemodel-fields)
	* [Associations](#basemodel-associations)
		* [oneToOne](#basemodel-associations-onetoone)
		* [oneToMany](#basemodel-associations-onetomany)
		* [manyToMany](#basemodel-associations-manytomany)
* [Interfaces](#interfaces)

# How does it work?<a name="how-does-it-work"></a>
The models are defined as classes in the respective service (see [Services](services#model)) inheriting from the [BaseModel abstract class](#basemodel)

# BaseModel class<a name="basemodel"></a>
Abstract class with the necessary configuration to create a [Sequelize](http://docs.sequelizejs.com/manual/tutorial/models-definition.html) model.

## Properties<a name="basemodel-properties"></a>
* app(readOnly): any - Feathers Application 
* component(readOnly): string - Component Name
* name(readOnly): string - Model Name (needed to access to the model through app.getModel)
* sequelizeClient(readOnly): any - Sequelize Client (check [Feathers Sequelize](https://docs.feathersjs.com/api/databases/sequelize.html))
* fields(readOnly): Array<any> - Fields of the model
* options(read/write): any - Extra options for a model
* associations(readOnly): Array<IAssociation> - Associations definition (check [Associations](#associations)).
* identity(readOnly): Name of the table on the database

## Methods<a name="basemodel-methods"></a>
### Public
* getSequelizeModel()
	* returns Sequelize Object that represents the model.

### Protected
* define()
	* returns
	``` javascript
	{
		name: string, // PascalCase standard for models name
		fields: any (check [Fields Definition](#fields))
	}
	```

Abstract method to overridden by the subclass to define the name and fields of the model. 

* setOptions()
	* returns Sequelize model options (check [Sequelize Options](http://docs.sequelizejs.com/manual/tutorial/models-definition.html#configuration))

This method should be defined when the model needs to add specific [Sequelize options](http://docs.sequelizejs.com/manual/tutorial/models-definition.html#configuration). By default all the models has the freezeTableName property set to true and the tableName equals to the [BaseModel](#basemodel) property: **identity**.

* setAssociations()
	* returns [IAssociation](#interfaces-iassociation)

See [Associations](#associations)

### Private
* createModel()
Calls the sequelizeClient to define and configure(including associations) the Sequelize model  (See [Sequelize Model](http://docs.sequelizejs.com/manual/tutorial/models-definition.html))

* getAssosiationsSetup()
	* returns Function

The return Function configures the [Sequelize associations](http://docs.sequelizejs.com/manual/tutorial/associations.html).

## Fields<a name="basemodel-fields"></a>
Included in the object returned by the **define** function.

Object with the fields of the table in the database as properties in camelCase (changed to snake_case when is defined in the database) and each of these properties is an object with the Sequelize respective definition. Example of this definitions are: type (check [Sequelize types](http://docs.sequelizejs.com/manual/tutorial/models-definition.html#data-types)), autoIncrement, primaryKey, allowNull, etc. See [Sequelize Fields](http://docs.sequelizejs.com/manual/tutorial/models-definition.html).

Example
``` javascript
{
	id: {
		type: Sequelize.INTEGER,
		autoIncrement: true,
		primaryKey: true
	},
	name: {
		type: Sequelize.STRING(25),
		allowNull: false
	}
}
```

## Associations<a name="basemodel-associations"></a>
Check [Sequelize Associations](http://docs.sequelizejs.com/manual/tutorial/associations.html).

Example of an object returned ([IAssociation](#interfaces-iassociation)) by **setAssociations**

``` javascript
{
    oneToOne: [{
        model: 'Member',
        as: 'member',
        source: true
    }, {
        model: 'Harvest',
        as: 'harvest',
        source: true
    }],
    oneToMany: [{
        model: 'PersonDiscipleship',
	as: 'discipleshipsReceived',
        source: true,
        foreignKey: 'discipleId'
	}],
    manyToMany: [{
        model: 'Person',
        as: 'relative',
        through: 'Family',
        foreignKey: 'personId'
    }, {
        model: 'Person',
        as: 'family',
        through: 'Family',
        foreignKey: 'familyId'
    }]
}
```

### oneToOne and oneToMany
``` javascript
{
    model: string,
    as: string,
    [source]: boolean,
    [foreignKey]: string
}
```

* model - Name of the model to which it is associated (The name defined in the property name of the **define** function).
* as - Alias of the model when querying.
* source - Set to true if the foreign key is added to the relation model.
* foreignKey - Define a custom foreign key (by default it sets the foreign key addind the suffix "Id" to the name of the table in camel case - example userId).

### manyToMany
``` javascript
{
    model: string,
    as: string,
    foreignKey: string,
    through: string
}
```

* model - Name of the model to which it is associated (The name defined in the property name of the **define** function).
* as - Alias of the model when querying.
* foreignKey - Define the foreign key in the intermediate table.
* through - Intermadiate model name (The name defined in the property name of the **define** function).

# Interfaces
### IAssociation<a name="interfaces-iassociation"></a>
``` javascript
{
    oneToOne?: Array<IAssociationOption>;
    oneToMany?: Array<IAssociationOption>;
    manyToMany?: Array<IAssociationOption>;
}
```

### IAssociationOption<a name="interfaces-iassociationoption"></a>
``` javascript
{
    model: string;
    as: string;
    foreignKey?: string;
    sourceKey?: string;
    targetKey?: string;
    through?: string;
    source?: boolean;
}
```

# Querying

Check [Feathers Querying](https://docs.feathersjs.com/api/databases/querying.html) and [Sequelize Querying](http://docs.sequelizejs.com/manual/tutorial/querying.html).