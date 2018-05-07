# MockDatabase

## Usage

1. Create a class and inherit MockContext (located in MockDatabase.Context namespace)
2. Define entities on the class as generic type parameters of MockCollections (located in MockDatabase.Context namespace)
3. Use the SeedingConfigurationBuilder<TContext> to create the database (MockDatabase.API)
4. You can access the entities as properties defined on the MockContext concrete class

https://i.imgur.com/XkqgEfw.png

https://i.imgur.com/b797Ql6.png

**If you want to immediately create the mock data simply use;**

`using MockDatabase.API`

`SeedingConfigurationBuilder<TContext> builder = new SeedingConfigurationBuilder<TContext>();`

 `var data = builder.Build();`


## How it works

The SeedingConfigurationBuilder class will create an ISeedingConfiguration implementation.

ISeedingConfiguration is responsible for creating a TMockContext and uses IMockCollectionSeedingProfiles.

IMockCollectionSeedingProfiles are responsible for creating entries of an entity/model class using IPropertySeeders.

These PropertySeeders are responsible for creating entries for the properties defined on the entity/model classes.


## Building a database

By default, the ISeedingConfiguration will create random data for built in types and null for user defined classes. For each property on an entity/model class.

You can supply a List of data to be used to create entries of a property.

In this way you can supply data for user defined classes or get random data more specific to your solution.

You can supply custom data for properties using the API below. Random entries of the list of data you pass in are used when the database is created.


## Relationships

Any relationships between entities/models (1:M, 1:1) will attempt to be resolved automatically if you do not supply custom data.