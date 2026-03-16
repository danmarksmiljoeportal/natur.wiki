The following page is intended for users receiving a backup of the Naturdatabasen Master Database and using it to query relevant data for the "NFI skovstatistik" Activity Type ("form" for collecting data).

Activity, Sections and Fields

First we will explain all the tables that have information about the form and how you can extract these "defintions".

The "NFI skovstatistik" form is ProgID=1125 and it is identified by data in this table.

`SELECT * FROM [C01Sys].[Program] WHERE ProgID=1125`

If you want to extract all the answer sheets (instances of answering the form which in the system is called "aktivitet") for the activity type, you will use the following script:

'SELECT * FROM [A02Akt].[Aktivitet] WHERE ProgID=1125'
* To see the location and geometry of any activity, use `SELECT * FROM [A01Sted].[Sted] WHERE StedID IN (SELECT StedID FROM [A02Akt].[Aktivitet] WHERE ProgID=1125)`
 

The form contains a number of sections called [DelAktivitetDefinition]. The list of these can be extracted using this script.

`SELECT * FROM [C01Sys].[DelAktivitetDefinition] WHERE ProgID=1125`
<img width="773" height="199" alt="image" src="https://github.com/user-attachments/assets/079a651d-f197-40e8-988d-3b2cbec0bc93" />
* VBVID refers to rules that specify that the section is only available given certain answers have been given to certain fields in the form. Basically, it means that not all answer sheets have data for this section as the section is only shown in certain circumstances.
* MultiChoice=1 means that for one answer sheet, a user may answer the section multiple times. In pseudo technical terms, the class (section) may have more than one object for one answer sheet with multiple attributes for each object.

Within each section are a number of RegDefs (fields). To find all fields in a section, you need to extract the [DelAktDefID] from the relevant section (see table above) and insert into the following query. We used "Sampling Unit" section as example.

`SELECT * FROM [C01Sys].[RegDefinition] WHERE DelAktDefID=20690`
<img width="782" height="67" alt="image" src="https://github.com/user-attachments/assets/bc65a41d-4b50-43d3-92c5-e3e1693b652b" />
* RegTypeID identifies what types of answers the fields allows. Options are:
* * 1: NumReg - receives answers as numbers
* * 2: KodeReg - multichoice field receiving answers from a definite list of options.
* * 3: Txtreg - receives answers as text
* * 4: ArtReg - receives answers as selected species from the system taxonlist.
* * 5: NatTypeReg - receives answers as selected nature types from the system nature type list.

So if you want to find out what answer was given to any fields within sections, you need to use different queries depending on the RegTypeID of the field. You will also need the RegDefID to get the specific answers.


