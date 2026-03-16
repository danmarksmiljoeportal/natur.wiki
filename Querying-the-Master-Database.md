The following page is intended for users receiving a backup of the Naturdatabasen Master Database and using it to query relevant data for the "NFI skovstatistik" Activity Type ("form" for collecting data).

# Activity Type and Activity

First we will explain all the tables that have information about the form and how you can extract these "defintions".

The "NFI skovstatistik" form is ProgID=1125 and it is identified by data in this table.

`SELECT * FROM [C01Sys].[Program] WHERE ProgID=1125`

If you want to extract all the answer sheets (instances of answering the form which in the system is called "aktivitet") for the activity type, you will use the following script:

`SELECT * FROM [A02Akt].[Aktivitet] WHERE ProgID=1125`

* To see the location and geometry of any activity of this activity type, use `SELECT * FROM [A01Sted].[Sted] WHERE StedID IN (SELECT StedID FROM [A02Akt].[Aktivitet] WHERE ProgID=1125)`

# DelAktivitetDefinition and DelAktivitet

The form contains a number of sections called [DelAktivitetDefinition]. The list of these can be extracted using this script.

`SELECT * FROM [C01Sys].[DelAktivitetDefinition] WHERE ProgID=1125`
<img width="773" height="199" alt="image" src="https://github.com/user-attachments/assets/079a651d-f197-40e8-988d-3b2cbec0bc93" />

* VBVID refers to rules that specify that the section is only available given certain answers have been given to certain fields in the form. Basically, it means that not all answer sheets have data for this section as the section is only shown in certain circumstances.
* MultiChoice=1 means that for one answer sheet, a user may answer the section multiple times. In pseudo technical terms, the class (section) may have more than one object for one answer sheet with multiple attributes for each object.

When a user fills in fields of a section, an object called a DelAktivitet will be created to contain those answers. Get these using the following script.

`SELECT * FROM [A02Akt].[DelAktivitet] WHERE DelAktDefID IN (SELECT DelAktDefID FROM [C01Sys].[DelAktivitetDefinition] WHERE ProgID=1125)`

<img width="457" height="185" alt="image" src="https://github.com/user-attachments/assets/271ddc40-1801-479e-9254-e1a9b0c8f6e0"/><br>

* Use AktID to find out what specific answer sheet the answer object belongs to.
* DelAktDefID is a reference to the section to which the object belongs.
* Bemaerk is a comment field in which the user may have added text.

# RegDefs and Regs

Within each section are a number of RegDefs (fields). To find all fields in a section, you need to extract the [DelAktDefID] from the relevant section (see table above) and insert into the following query. We used "Sampling Unit" section as example which has DelAktDefID=20690.

`SELECT * FROM [C01Sys].[RegDefinition] WHERE DelAktDefID=20690`
<img width="782" height="67" alt="image" src="https://github.com/user-attachments/assets/bc65a41d-4b50-43d3-92c5-e3e1693b652b" />

* RegTypeID identifies what types of answers the fields allows. Options are:
* * 1: NumReg - receives answers as numbers _(see more information on the definition via [C01Sys].[NumRegDef])_
* * 2: KodeReg - multichoice field receiving answers from a definite list of options _(see more information on the definition via [C01Sys].[KodeRegDef])_
* * 3: Txtreg - receives answers as text _(see more information on the definition via [C01Sys].[TxtRegDef])_
* * 4: ArtReg - receives answers as selected species from the system taxonlist _(see more information on the definition via [C01Sys].[ArtRegDef])_
* * 5: NatTypeReg - receives answers as selected nature types from the system nature type list _(see more information on the definition via [C01Sys].[NatTypeRegDef])_

So if you want to find out what answer was given to any fields within sections, you need to use different queries depending on the RegTypeID of the field. You will also need the RegDefID of the field to get the specific answers.

To extract answers from a NumReg field for a specific RegDefID, you will fx use the following script.

`SELECT * FROM [D01Data].[NumReg] WHERE RegDefID=103710`

<img width="458" height="129" alt="image" src="https://github.com/user-attachments/assets/ad4ebc25-b8fb-44c2-a604-5ac14cccf34b" />

To extract answers from a KodeReg field for a specific RegDefID, you will fx use the following script.

`SELECT * FROM [D01Data].[KodeReg] WHERE RegDefID=103672`

<img width="721" height="119" alt="image" src="https://github.com/user-attachments/assets/6f7c547a-0fd4-4c82-8313-76a8a8e5ee94" />

* To interpret the answered KodeID, use the following script: 

`SELECT * FROM [C01Sys].[Kode] WHERE KodeID=4086602`

To extract answers from a TxtReg field for a specific RegDefID, you will fx use the following script.
NOT RELEVANT AS "NFI skovstatistik" DOES NOT USE TXTREG

To extract answers from a ArtReg field for a specific RegDefID, you will fx use the following script.

`SELECT * FROM [D01Data].[ArtReg] WHERE RegDefID=103828`

<img width="1377" height="121" alt="image" src="https://github.com/user-attachments/assets/4bf6de6e-3af0-4650-8a77-6f0beaaeba24" />

* The type of species is found in column ArtID. To look up what species it is, use `SELECT * FROM [C02Art].[Art] WHERE ArtID=767`
* If Hyppighed column has values, it means we collected additional information (count) of the species.
* You can ignore most other columns as they are not used for this activity type.

To extract answers from a NatTypeReg field for a specific RegDefID, you will fx use the following script.
NOT RELEVANT AS "NFI skovstatistik" DOES NOT USE NATTYPEREG