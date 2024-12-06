The following page aims to support external parties who wish to transfer nature occurrence data to Naturdatabasen from an exising data repository. I.e. it is not intended for developers who wish to build up a new flexible data entry software that can support existing and future activity types. 

Please refer to Swagger for reference when we refer to methods in the API. List of Swagger endpoints is [here](https://github.com/danmarksmiljoeportal/natur/wiki).

You will use the method `POST/activities` to create a new activity. But before you can do this, you need to investigate how to format your input object. This requires extensive configuration of your data.

# Activity Type
Before you post an Activity, you need to find out what type of Activity Type it will belong to.
You can find the list of Activity Types via the method `GET/metadata/programs`.
What you need is the `id` of active children programs. Fx.
![image](https://github.com/user-attachments/assets/b8f6e883-d1ae-4c47-9d93-2fc0efb3ba78)

# Activity Type Definition
Once you have found the `id` of the relevant activity type, you need to know how the activity type requires your activity object to be set up.
Insert the `id` into the method `GET/metadata/programs/{id}` and set `includeActivityDefinitions=TRUE`.
You will now be presented with a definition of the object structure in which you can insert data.

In the following, we will only explain those attributes that an external data provider will need to interpret. The definition contains attributes that developers will not need to understand as they are only relevant when building up a user interface for inserting data to the activity, but which will not be relevant when just needing to transfer data from an external data repository. 

For attributes that are not explained in the following, we expect developers to just send _null_ or exclude from input.

## Activity Type Definition - Core Object Attributes
Contains general information of how data of activities of this activity type must be set up.

* `id`: the activity type identifier. You will need this when adding the activity object to explain the definition being used.
* `name`: the name of the activity type.
* `active`: whether the activity type allows new activities to be added.
* `isLine`: activities require a main location geometry to be added. This attribute defines whether the geometry type of this location can be a line.
* `isPoint`: activities require a main location geometry to be added. This attribute defines whether the geometry type of this location can be a point.
* `isShape`: activities require a main location geometry to be added. This attribute defines whether the geometry type of this location can be a polygon.

## Activity Type Definition - Sub Activity Object Attributes
Data in activities are grouped into sub activities under which are then the registrations. Some data can also be specified directly on the sub activity object. 

* `id`: the sub activity type identifier. You will need this when adding the sub activity object to an activty to explain the definition being used.
* `name`: the name of the sub activity type.
* `isMultiChoice`: when true, it means an activity can consist of multiple sub activities of this sub activity type.
* `isLocationVisible`: when true, it means that a geometry object can be added to a subactivity of this type.
* `isPoint`: when true and when `IsLocationVisible` is true, it means that a Point geometry object can be added to a subactivity of this type.
* `isShape`: when true and when `IsLocationVisible` is true, it means that a Shape geometry object can be added to a subactivity of this type.
* `isLine`: when true and when `IsLocationVisible` is true, it means that a Line geometry object can be added to a subactivity of this type.
* `isLocationRequired`: when true and when `IsLocationVisible` is true, it means that the sub activity must include a geometry to be completed.
* `vbvid`: when it has a value, it means that this type of sub activity may only be added given a registration somewhere else in the activity has a specific value set. Read [this section](https://github.com/danmarksmiljoeportal/natur/wiki/Post-Activities-to-API#vbv-rules) to understand VBV rules in detail.

## Activity Type Definition - Reg Definition Object Attributes
* `id`: the registration type identifier. You will need this when adding the registration object to a sub activity object to explain the definition being used.
* `name`: the name of the reg definition type.
* `regTypeID`: defines the kind of data that can be entered into the registration. The regType also decides which attributes on a reg that will be accepted. When an attribute can only be used with certain regTypes, we will tag them below as fx (RegType: 2,3)







# VBV Rules