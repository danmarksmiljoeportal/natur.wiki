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
Registrations are specific fields that collect data and belong to sub activities. The system supports 6 types of attributes. Label, Number, Code, Text, Species, Nature Type, and Location. Label does not collect data but is purely meant to present information in collection forms. Typically used as sub section headers or explanatory help text.

* `regTypeID`: defines the kind of data that can be entered into the registration. There are 6 possible regtypes. 0: Label, 1: NumReg, 2: KodeReg, 3: TxtReg, 4: ArtReg, 5: NatTypereg, 6: StedReg. The regType also decides which attributes on a reg that will be accepted. When an attribute can only be used with certain regTypes, we will tag them as fx "(RegType: 2,3)" meaning that this attribute is only used for KodeReg and TxtReg.
* `id`: the registration definition identifier. You will need this when adding the registration object to a sub activity object to explain the definition being used (RegType: All).
* `name`: the name of the reg definition type (RegType: All).
* `unit`: The unit of measurement for data collected (RegType: 1).
* `codeListId`: A reference to the list of possible codes that can be selected for a field (RegType: 2). You must use the method `GET/metadata/codes` in order to find out what the possible codes are for the list.
* `speciesListTypeId`: A reference to possible species that can be selected for this field (RegType: 4). You must use the method `GET/metadata/species/search` in order to find out what the possible codes are for the list. Use it with the ListTypeId value and IncludeChildren=FALSE. 
* `speciesTypeCodeListId`: A reference to a code list of additional information that can be attached to a species registration (RegType: 4). The label to explain what data is stored in this field is specified in attribute `typeCodeLabel`. You must use the method `GET/metadata/codes` in order to find out what the possible codes are for the list.
* `speciesAreaCodeListId`: A reference to a code list of additional information that can be attached to a species registration (RegType: 4). The label to explain what data is stored in this field is specified in attribute `arealCodeLabel`. You must use the method `GET/metadata/codes` in order to find out what the possible codes are for the list.
* `speciesFrequencyCodeListId`: A reference to a code list of additional information that can be attached to a species registration (RegType: 4). The labels to explain what data is stored in this field is specified in attributes `frequencyLabel` and `frequencyPostLabel`. You must use the method `GET/metadata/codes` in order to find out what the possible codes are for the list.
* `isFrequency`: when true, it means that user can add an integer to specify the number of occurrences of the species that was seen (RegType: 4). This setting is never used at the same time as `speciesFrequencyCodeListId` as they serve the same purpose but in different ways. The attributes `frequencyLabel` and `frequencyPostLabel` may offer additional information as to how this value is measured.
* `natureTypeListId`: A reference to a list of nature types (RegType: 5). You must use the method `GET/metadata/natureTypes` in order to find out what the possible codes are for the list.
* `isHidePercentShare`: When set to FALSE, it means that we allow collection of a percentage value together with the nature type registration (RegType: 5). The percentage value typically represents the percentage of the activity geometry that is covered by the chosen nature type.
* `isOptional`: When set to FALSE, it means that this registration must contain a value before the activity is seen as completed. When not completed, it will be impossible to change the status of the activity to submitted (using method `POST/activities/{id}/status`).


# VBV Rules