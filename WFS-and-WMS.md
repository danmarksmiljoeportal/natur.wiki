Natur offers distribution tables that extract data from the main database and expose these in a simplified model to data consumers. These data consumers are e.g. geoserver (exposing the data as wfs/wms as well as "data banks" that offer ease access to large datasets). Below, we will explain each distribution table offered, where each column in each distribution table gets its data from, as well as how this data is consumed (especially how the geoserver filters the data for different themes).

## Distribution Table: [ART_BILAGSARTER]
Extract one record per location having at least one StatusDeclarationXGeometry from Jord to the distribution database in Arealdata

## WFS example of data
https://naturarealdatageo.miljoeportal.dk/geoserver/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:ART_BILAGSARTER&version=2.0.0
https://naturarealdatageo.miljoeportal.dk/geoserver/ows?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:ART_BILAGSARTER&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | ?? | [dbo].[ART_BILAGSARTER].[??]| 
| Lokalitetsnr | nvarchar(64)| [dbo].[ART_BILAGSARTER].[??] | 
| Link | nvarchar(128)| [dbo].[ART_BILAGSARTER].[??] | 
| ArtRegID | nvarchar(128)| [dbo].[ART_BILAGSARTER].[??] | 
| Indsamlingsformal | nvarchar(128)| [dbo].[ART_BILAGSARTER].[??] | 
| AnsvarligInstitution | nvarchar(128)| [dbo].[ART_BILAGSARTER].[??] | 
| Feltregistrering | nvarchar(128)| [dbo].[ART_BILAGSARTER].[??] | 
| DanskNavn | nvarchar(128)| [dbo].[ART_BILAGSARTER].[??] | 
| VidenskabeligtNavn | nvarchar(128)| [dbo].[ART_BILAGSARTER].[??] | 
| Rige| nvarchar(128)| [dbo].[ART_BILAGSARTER].[??] | 

