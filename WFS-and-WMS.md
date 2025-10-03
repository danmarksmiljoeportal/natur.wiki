Natur offers distribution tables that extract data from the main database and expose these in a simplified model to data consumers. These data consumers are e.g. geoserver (exposing the data as wfs/wms as well as "data banks" that offer ease access to large datasets). Below, we will explain each distribution table offered, where each column in each distribution table gets its data from, as well as how this data is consumed (especially how the geoserver filters the data for different themes).

## Distribution Table: [ART_BILAGSARTER]
Extract one record per positive occurrence registration from Naturdatabasen that is specied to belong to one of the lists ("Habitatdirektivet - Bilag II" OR "Habitatdirektivet - Bilag IV" OR "Habitatdirektivet - Bilag V") AND where status is ("KS3 Godkendt" OR "KS3B Delgodkendt").

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:ART_BILAGSARTER&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:ART_BILAGSARTER&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[ART_BILAGSARTER].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[ART_BILAGSARTER].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[ART_BILAGSARTER].[Link] | 
| ArtRegID | int | [dbo].[ART_BILAGSARTER].[ArtRegID] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[ART_BILAGSARTER].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[ART_BILAGSARTER].[AnsvarligInstitution] | 
| Feltregistrering | datetime | [dbo].[ART_BILAGSARTER].[Feltregistrering] | 
| DanskNavn | nvarchar(64) | [dbo].[ART_BILAGSARTER].[DanskNavn] | 
| VidenskabeligtNavn | nvarchar(64)| [dbo].[ART_BILAGSARTER].[VidenskabeligtNavn] | 
| Rige| nvarchar(64)| [dbo].[ART_BILAGSARTER].[Rige] | 
| Punktgeometri| geometry | [dbo].[ART_BILAGSARTER].[Punktgeometri] | 
| Usikkerhed | float | [dbo].[ART_BILAGSARTER].[Usikkerhed] | 
| StedNavn| nvarchar(100)| [dbo].[ART_BILAGSARTER].[StedNavn] | 
| AdministrativeLister| nvarchar(1024)| [dbo].[ART_BILAGSARTER].[AdministrativeLister] | 
| KSStatus| nvarchar(100) | [dbo].[ART_BILAGSARTER].[KSStatus] | 
| Godkendt| bit | [dbo].[ART_BILAGSARTER].[Godkendt] | 

## Distribution Table: [ART_INVASIVEARTER]
Extract one record per positive occurrence registration from Naturdatabasen that is specied to belong to the either list ("EU-listen" OR "Invasive arter") AND where status is ("KS3 Godkendt" OR "KS3B Delgodkendt").

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:ART_INVASIVEARTER&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:ART_INVASIVEARTER&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[ART_INVASIVEARTER].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[ART_INVASIVEARTER].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[ART_INVASIVEARTER].[Link] | 
| ArtRegID | int | [dbo].[ART_INVASIVEARTER].[ArtRegID] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[ART_INVASIVEARTER].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[ART_INVASIVEARTER].[AnsvarligInstitution] | 
| Feltregistrering | datetime | [dbo].[ART_INVASIVEARTER].[Feltregistrering] | 
| DanskNavn | nvarchar(64) | [dbo].[ART_INVASIVEARTER].[DanskNavn] | 
| VidenskabeligtNavn | nvarchar(64)| [dbo].[ART_INVASIVEARTER].[VidenskabeligtNavn] | 
| Rige| nvarchar(64)| [dbo].[ART_INVASIVEARTER].[Rige] | 
| Punktgeometri| geometry | [dbo].[ART_INVASIVEARTER].[Punktgeometri] | 
| Usikkerhed | float | [dbo].[ART_INVASIVEARTER].[Usikkerhed] | 
| StedNavn| nvarchar(100)| [dbo].[ART_INVASIVEARTER].[StedNavn] | 
| AdministrativeLister| nvarchar(1024)| [dbo].[ART_INVASIVEARTER].[AdministrativeLister] | 
| KSStatus| nvarchar(100) | [dbo].[ART_INVASIVEARTER].[KSStatus] | 
| Godkendt| bit | [dbo].[ART_INVASIVEARTER].[Godkendt] | 

## Distribution Table: [ART_ROEDLISTEARTER]
Extract one record per positive occurrence registration from Naturdatabasen that is specied to belong to the list "Rødlistearter" (either "Kritisk truet (CR)" OR "Truet (EN)" OR "Næsten truet (NT)" OR "Regionalt uddød (RE)" OR "Sårbar (VU)") AND where status is ("KS3 Godkendt" OR "KS3B Delgodkendt").

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:ART_ROEDLISTEARTER&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws::ART_ROEDLISTEARTER&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[ART_ROEDLISTEARTER].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[ART_ROEDLISTEARTER].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[ART_ROEDLISTEARTER].[Link] | 
| ArtRegID | int | [dbo].[ART_ROEDLISTEARTER].[ArtRegID] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[ART_ROEDLISTEARTER].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[ART_ROEDLISTEARTER].[AnsvarligInstitution] | 
| Feltregistrering | datetime | [dbo].[ART_ROEDLISTEARTER].[Feltregistrering] | 
| DanskNavn | nvarchar(64) | [dbo].[ART_ROEDLISTEARTER].[DanskNavn] | 
| VidenskabeligtNavn | nvarchar(64)| [dbo].[ART_ROEDLISTEARTER].[VidenskabeligtNavn] | 
| Rige| nvarchar(64)| [dbo].[ART_ROEDLISTEARTER].[Rige] | 
| Punktgeometri| geometry | [dbo].[ART_ROEDLISTEARTER].[Punktgeometri] | 
| Usikkerhed | float | [dbo].[ART_ROEDLISTEARTER].[Usikkerhed] | 
| StedNavn| nvarchar(100)| [dbo].[ART_ROEDLISTEARTER].[StedNavn] | 
| AdministrativeLister| nvarchar(1024)| [dbo].[ART_ROEDLISTEARTER].[AdministrativeLister] | 
| KSStatus| nvarchar(100) | [dbo].[ART_ROEDLISTEARTER].[KSStatus] | 
| Godkendt| bit | [dbo].[ART_ROEDLISTEARTER].[Godkendt] | 

## Distribution Table: [GEN_ARTSFUND_LN]
Extract one record per activity from Naturdatabasen that belongs to the Program "Generelle artsfund" and is a line geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:GEN_ARTSFUND_LN&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:GEN_ARTSFUND_LN&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[GEN_ARTSFUND_LN].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[GEN_ARTSFUND_LN].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[GEN_ARTSFUND_LN].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[GEN_ARTSFUND_LN].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[GEN_ARTSFUND_LN].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[GEN_ARTSFUND_LN].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[GEN_ARTSFUND_LN].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[GEN_ARTSFUND_LN].[StedNavn] | 
| Program | nvarchar(64)| [dbo].[GEN_ARTSFUND_LN].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[GEN_ARTSFUND_LN].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[GEN_ARTSFUND_LN].[KSStatus] | 
| Godkendt | bit | [dbo].[GEN_ARTSFUND_LN].[Godkendt] | 
| Linjegeometri | geometry | [dbo].[GEN_ARTSFUND_LN].[Linjegeometri] | 

## Distribution Table: [GEN_ARTSFUND_FL]
Extract one record per activity from Naturdatabasen that belongs to the Program "Generelle artsfund" and is a polygon geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:GEN_ARTSFUND_FL&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:GEN_ARTSFUND_FL&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[GEN_ARTSFUND_FL].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[GEN_ARTSFUND_FL].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[GEN_ARTSFUND_FL].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[GEN_ARTSFUND_FL].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[GEN_ARTSFUND_FL].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[GEN_ARTSFUND_FL].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[GEN_ARTSFUND_FL].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[GEN_ARTSFUND_FL].[StedNavn] | 
| Program | nvarchar(64)| [dbo].[GEN_ARTSFUND_FL].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[GEN_ARTSFUND_FL].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[GEN_ARTSFUND_FL].[KSStatus] | 
| Godkendt | bit | [dbo].[GEN_ARTSFUND_FL].[Godkendt] | 
| Fladegeometri | geometry | [dbo].[GEN_ARTSFUND_FL].[Fladegeometri] | 

## Distribution Table: [GEN_ARTSFUND_PKT]
Extract one record per activity from Naturdatabasen that belongs to the Program "Generelle artsfund" and is a point geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:GEN_ARTSFUND_PKT&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:GEN_ARTSFUND_PKT&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[GEN_ARTSFUND_PKT].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[GEN_ARTSFUND_PKT].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[GEN_ARTSFUND_PKT].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[GEN_ARTSFUND_PKT].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[GEN_ARTSFUND_PKT].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[GEN_ARTSFUND_PKT].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[GEN_ARTSFUND_PKT].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[GEN_ARTSFUND_PKT].[StedNavn] | 
| Program | nvarchar(64)| [dbo].[GEN_ARTSFUND_PKT].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[GEN_ARTSFUND_PKT].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[GEN_ARTSFUND_PKT].[KSStatus] | 
| Godkendt | bit | [dbo].[GEN_ARTSFUND_PKT].[Godkendt] | 
| Punktgeometri | geometry | [dbo].[GEN_ARTSFUND_PKT].[Punktgeometri] | 

## Distribution Table: [KORTLAEG_LEVESTEDER_FL]
Extract one record per activity from Naturdatabasen that belongs to the Program "Kortlægning af levesteder" and is a polygon geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:KORTLAEG_LEVESTEDER_FL&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:KORTLAEG_LEVESTEDER_FL&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[KORTLAEG_LEVESTEDER_FL].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[KORTLAEG_LEVESTEDER_FL].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[KORTLAEG_LEVESTEDER_FL].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[KORTLAEG_LEVESTEDER_FL].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[KORTLAEG_LEVESTEDER_FL].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[KORTLAEG_LEVESTEDER_FL].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[KORTLAEG_LEVESTEDER_FL].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[KORTLAEG_LEVESTEDER_FL].[StedNavn] | 
| Program | nvarchar(64)| [dbo].[KORTLAEG_LEVESTEDER_FL].[Program] | 
| AktivitetsType | geometry | [dbo].[KORTLAEG_LEVESTEDER_FL].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[KORTLAEG_LEVESTEDER_FL].[KSStatus] | 
| Godkendt | bit | [dbo].[KORTLAEG_LEVESTEDER_FL].[Godkendt] | 
| Fladegeometri | geometry | [dbo].[KORTLAEG_LEVESTEDER_FL].[Fladegeometri] | 

## Distribution Table: [KORTLAEG_LEVESTEDER_PKT]
Extract one record per activity from Naturdatabasen that belongs to the Program "Kortlægning af levesteder" and is a point geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:KORTLAEG_LEVESTEDER_PKT&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:KORTLAEG_LEVESTEDER_PKT&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[KORTLAEG_LEVESTEDER_PKT].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[KORTLAEG_LEVESTEDER_PKT].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[KORTLAEG_LEVESTEDER_PKT].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[KORTLAEG_LEVESTEDER_PKT].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[KORTLAEG_LEVESTEDER_PKT].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[KORTLAEG_LEVESTEDER_PKT].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[KORTLAEG_LEVESTEDER_PKT].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[KORTLAEG_LEVESTEDER_PKT].[StedNavn] | 
| Program | nvarchar(64)| [dbo].[KORTLAEG_LEVESTEDER_PKT].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[KORTLAEG_LEVESTEDER_PKT].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[KORTLAEG_LEVESTEDER_PKT].[KSStatus] | 
| Godkendt | bit | [dbo].[KORTLAEG_LEVESTEDER_PKT].[Godkendt] | 
| Punktgeometri | geometry | [dbo].[KORTLAEG_LEVESTEDER_PKT].[Punktgeometri] | 

## Distribution Table: [KORTLAEG_NATURTYPER_FL]
Extract one record per activity from Naturdatabasen that belongs to the Program "Kortlægning af naturtyper" and is a polygon geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:KORTLAEG_NATURTYPER_FL&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:KORTLAEG_NATURTYPER_FL&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[KORTLAEG_NATURTYPER_FL].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[KORTLAEG_NATURTYPER_FL].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[KORTLAEG_NATURTYPER_FL].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[KORTLAEG_NATURTYPER_FL].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[KORTLAEG_NATURTYPER_FL].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[KORTLAEG_NATURTYPER_FL].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[KORTLAEG_NATURTYPER_FL].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[KORTLAEG_NATURTYPER_FL].[StedNavn] | 
| Program | nvarchar(128)| [dbo].[KORTLAEG_NATURTYPER_FL].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[KORTLAEG_NATURTYPER_FL].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[KORTLAEG_NATURTYPER_FL].[KSStatus] | 
| Godkendt | bit | [dbo].[KORTLAEG_NATURTYPER_FL].[Godkendt] | 
| Fladegeometri | geometry | [dbo].[KORTLAEG_NATURTYPER_FL].[Fladegeometri] | 
| Naturtype | nvarchar(250) | [dbo].[KORTLAEG_NATURTYPER_FL].[Naturtype] | 
| ArealandelPct | float | [dbo].[KORTLAEG_NATURTYPER_FL].[ArealandelPct] | 
| NaturTilstandsIndeks | float | [dbo].[KORTLAEG_NATURTYPER_FL].[NaturTilstandsIndeks] | 
| StrukturIndeks | float | [dbo].[KORTLAEG_NATURTYPER_FL].[StrukturIndeks] | 
| ArtsIndeks | float | [dbo].[KORTLAEG_NATURTYPER_FL].[ArtsIndeks] | 
| Stjernearter1 | int | [dbo].[KORTLAEG_NATURTYPER_FL].[Stjernearter1] | 
| Stjernearter2 | int | [dbo].[KORTLAEG_NATURTYPER_FL].[Stjernearter2] | 
| Problemarter | int | [dbo].[KORTLAEG_NATURTYPER_FL].[Problemarter] | 
| P25-noeglepunkt | nvarchar(250) | [dbo].[KORTLAEG_NATURTYPER_FL].[P25-noeglepunkt] | 


## Distribution Table: [KORTLAEG_NATURTYPER_PKT]
Extract one record per activity from Naturdatabasen that belongs to the Program "Kortlægning af naturtyper" and is a point geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:KORTLAEG_NATURTYPER_PKT&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:KORTLAEG_NATURTYPER_PKT&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[KORTLAEG_NATURTYPER_PKT].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[KORTLAEG_NATURTYPER_PKT].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[KORTLAEG_NATURTYPER_PKT].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[KORTLAEG_NATURTYPER_PKT].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[KORTLAEG_NATURTYPER_PKT].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[KORTLAEG_NATURTYPER_PKT].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[KORTLAEG_NATURTYPER_PKT].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[KORTLAEG_NATURTYPER_PKT].[StedNavn] | 
| Program | nvarchar(128)| [dbo].[KORTLAEG_NATURTYPER_PKT].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[KORTLAEG_NATURTYPER_PKT].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[KORTLAEG_NATURTYPER_PKT].[KSStatus] | 
| Godkendt | bit | [dbo].[KORTLAEG_NATURTYPER_PKT].[Godkendt] | 
| Punktgeometri | geometry | [dbo].[KORTLAEG_NATURTYPER_PKT].[Fladegeometri] | 
| Naturtype | nvarchar(250) | [dbo].[KORTLAEG_NATURTYPER_PKT].[Naturtype] | 
| ArealandelPct | float | [dbo].[KORTLAEG_NATURTYPER_PKT].[ArealandelPct] | 
| NaturTilstandsIndeks | float | [dbo].[KORTLAEG_NATURTYPER_PKT].[NaturTilstandsIndeks] | 
| StrukturIndeks | float | [dbo].[KORTLAEG_NATURTYPER_PKT].[StrukturIndeks] | 
| ArtsIndeks | float | [dbo].[KORTLAEG_NATURTYPER_PKT].[ArtsIndeks] | 
| Stjernearter1 | int | [dbo].[KORTLAEG_NATURTYPER_PKT].[Stjernearter1] | 
| Stjernearter2 | int | [dbo].[KORTLAEG_NATURTYPER_PKT].[Stjernearter2] | 
| Problemarter | int | [dbo].[KORTLAEG_NATURTYPER_PKT].[Problemarter] | 
| P25-noeglepunkt | nvarchar(250) | [dbo].[KORTLAEG_NATURTYPER_PKT].[P25-noeglepunkt] | 

## Distribution Table: [NAT_BESIGTIGELSER_FL]
Extract one record per activity from Naturdatabasen that belongs to the Program "Besigtigelser" and is a polygon geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws::NAT_BESIGTIGELSER_FL&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:NAT_BESIGTIGELSER_FL&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[NAT_BESIGTIGELSER_FL].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[NAT_BESIGTIGELSER_FL].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[NAT_BESIGTIGELSER_FL].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[NAT_BESIGTIGELSER_FL].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[NAT_BESIGTIGELSER_FL].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[NAT_BESIGTIGELSER_FL].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[NAT_BESIGTIGELSER_FL].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[NAT_BESIGTIGELSER_FL].[StedNavn] | 
| Program | nvarchar(128)| [dbo].[NAT_BESIGTIGELSER_FL].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[NAT_BESIGTIGELSER_FL].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[NAT_BESIGTIGELSER_FL].[KSStatus] | 
| Godkendt | bit | [dbo].[NAT_BESIGTIGELSER_FL].[Godkendt] | 
| Fladegeometri | geometry | [dbo].[NAT_BESIGTIGELSER_FL].[Fladegeometri] | 
| Naturtype | nvarchar(250) | [dbo].[NAT_BESIGTIGELSER_FL].[Naturtype] | 
| ArealandelPct | float | [dbo].[NAT_BESIGTIGELSER_FL].[ArealandelPct] | 
| NaturTilstandsIndeks | float | [dbo].[NAT_BESIGTIGELSER_FL].[NaturTilstandsIndeks] | 
| StrukturIndeks | float | [dbo].[NAT_BESIGTIGELSER_FL].[StrukturIndeks] | 
| ArtsIndeks | float | [dbo].[NAT_BESIGTIGELSER_FL].[ArtsIndeks] | 
| Stjernearter1 | int | [dbo].[NAT_BESIGTIGELSER_FL].[Stjernearter1] | 
| Stjernearter2 | int | [dbo].[NAT_BESIGTIGELSER_FL].[Stjernearter2] | 
| Problemarter | int | [dbo].[NAT_BESIGTIGELSER_FL].[Problemarter] | 
| EstimeretNaturtilstand | nvarchar(250) | [dbo].[NAT_BESIGTIGELSER_FL].[EstimeretNaturtilstand] | 


## Distribution Table: [NAT_BESIGTIGELSER_LN]
Extract one record per activity from Naturdatabasen that belongs to the Program "Besigtigelser" and is a line geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:NAT_BESIGTIGELSER_LN&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:NAT_BESIGTIGELSER_LN&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[NAT_BESIGTIGELSER_LN].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[NAT_BESIGTIGELSER_LN].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[NAT_BESIGTIGELSER_LN].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[NAT_BESIGTIGELSER_LN].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[NAT_BESIGTIGELSER_LN].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[NAT_BESIGTIGELSER_LN].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[NAT_BESIGTIGELSER_LN].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[NAT_BESIGTIGELSER_LN].[StedNavn] | 
| Program | nvarchar(128)| [dbo].[NAT_BESIGTIGELSER_LN].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[NAT_BESIGTIGELSER_LN].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[NAT_BESIGTIGELSER_LN].[KSStatus] | 
| Godkendt | bit | [dbo].[NAT_BESIGTIGELSER_LN].[Godkendt] | 
| Linjegeometri | geometry | [dbo].[NAT_BESIGTIGELSER_LN].[Linjegeometri] | 
| Naturtype | nvarchar(250) | [dbo].[NAT_BESIGTIGELSER_LN].[Naturtype] | 
| ArealandelPct | float | [dbo].[NAT_BESIGTIGELSER_LN].[ArealandelPct] | 
| NaturTilstandsIndeks | float | [dbo].[NAT_BESIGTIGELSER_LN].[NaturTilstandsIndeks] | 
| StrukturIndeks | float | [dbo].[NAT_BESIGTIGELSER_LN].[StrukturIndeks] | 
| ArtsIndeks | float | [dbo].[NAT_BESIGTIGELSER_LN].[ArtsIndeks] | 
| Stjernearter1 | int | [dbo].[NAT_BESIGTIGELSER_LN].[Stjernearter1] | 
| Stjernearter2 | int | [dbo].[NAT_BESIGTIGELSER_LN].[Stjernearter2] | 
| Problemarter | int | [dbo].[NAT_BESIGTIGELSER_LN].[Problemarter] | 
| EstimeretNaturtilstand | nvarchar(250) | [dbo].[NAT_BESIGTIGELSER_LN].[EstimeretNaturtilstand] | 

## Distribution Table: [NAT_BESIGTIGELSER_PKT]
Extract one record per activity from Naturdatabasen that belongs to the Program "Besigtigelser" and is a point geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:NAT_BESIGTIGELSER_PKT&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:NAT_BESIGTIGELSER_PKT&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[NAT_BESIGTIGELSER_PKT].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[NAT_BESIGTIGELSER_PKT].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[NAT_BESIGTIGELSER_PKT].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[NAT_BESIGTIGELSER_PKT].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[NAT_BESIGTIGELSER_PKT].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[NAT_BESIGTIGELSER_PKT].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[NAT_BESIGTIGELSER_PKT].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[NAT_BESIGTIGELSER_PKT].[StedNavn] | 
| Program | nvarchar(128)| [dbo].[NAT_BESIGTIGELSER_PKT].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[NAT_BESIGTIGELSER_PKT].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[NAT_BESIGTIGELSER_PKT].[KSStatus] | 
| Godkendt | bit | [dbo].[NAT_BESIGTIGELSER_PKT].[Godkendt] | 
| Punktgeometri | geometry | [dbo].[NAT_BESIGTIGELSER_PKT].[Punktgeometri] | 
| Naturtype | nvarchar(250) | [dbo].[NAT_BESIGTIGELSER_PKT].[Naturtype] | 
| ArealandelPct | float | [dbo].[NAT_BESIGTIGELSER_PKT].[ArealandelPct] | 
| NaturTilstandsIndeks | float | [dbo].[NAT_BESIGTIGELSER_PKT].[NaturTilstandsIndeks] | 
| StrukturIndeks | float | [dbo].[NAT_BESIGTIGELSER_PKT].[StrukturIndeks] | 
| ArtsIndeks | float | [dbo].[NAT_BESIGTIGELSER_PKT].[ArtsIndeks] | 
| Stjernearter1 | int | [dbo].[NAT_BESIGTIGELSER_PKT].[Stjernearter1] | 
| Stjernearter2 | int | [dbo].[NAT_BESIGTIGELSER_PKT].[Stjernearter2] | 
| Problemarter | int | [dbo].[NAT_BESIGTIGELSER_PKT].[Problemarter] | 
| EstimeretNaturtilstand | nvarchar(250) | [dbo].[NAT_BESIGTIGELSER_PKT].[EstimeretNaturtilstand] | 

## Distribution Table: [OVERVAAGN_BILAGSARTER_FL]
Extract one record per activity from Naturdatabasen that belongs to the Program "Overvågning af bilagsarter m.m." and is a polygon geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:OVERVAAGN_BILAGSARTER_FL&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:OVERVAAGN_BILAGSARTER_FL&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[OVERVAAGN_BILAGSARTER_FL].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[OVERVAAGN_BILAGSARTER_FL].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[OVERVAAGN_BILAGSARTER_FL].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[OVERVAAGN_BILAGSARTER_FL].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[OVERVAAGN_BILAGSARTER_FL].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[OVERVAAGN_BILAGSARTER_FL].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[OVERVAAGN_BILAGSARTER_FL].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[OVERVAAGN_BILAGSARTER_FL].[StedNavn] | 
| Program | nvarchar(128)| [dbo].[OVERVAAGN_BILAGSARTER_FL].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[OVERVAAGN_BILAGSARTER_FL].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[OVERVAAGN_BILAGSARTER_FL].[KSStatus] | 
| Godkendt | bit | [dbo].[OVERVAAGN_BILAGSARTER_FL].[Godkendt] | 
| Fladegeometri | geometry | [dbo].[OVERVAAGN_BILAGSARTER_FL].[Fladegeometri] | 

## Distribution Table: [OVERVAAGN_BILAGSARTER_PKT]
Extract one record per activity from Naturdatabasen that belongs to the Program "Overvågning af bilagsarter m.m." and is a point geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:OVERVAAGN_BILAGSARTER_PKT&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:OVERVAAGN_BILAGSARTER_PKT&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[OVERVAAGN_BILAGSARTER_PKT].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[OVERVAAGN_BILAGSARTER_PKT].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[OVERVAAGN_BILAGSARTER_PKT].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[OVERVAAGN_BILAGSARTER_PKT].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[OVERVAAGN_BILAGSARTER_PKT].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[OVERVAAGN_BILAGSARTER_PKT].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[OVERVAAGN_BILAGSARTER_PKT].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[OVERVAAGN_BILAGSARTER_PKT].[StedNavn] | 
| Program | nvarchar(64)| [dbo].[OVERVAAGN_BILAGSARTER_PKT].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[OVERVAAGN_BILAGSARTER_PKT].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[OVERVAAGN_BILAGSARTER_PKT].[KSStatus] | 
| Godkendt | bit | [dbo].[OVERVAAGN_BILAGSARTER_PKT].[Godkendt] | 
| Punktgeometri | geometry | [dbo].[OVERVAAGN_BILAGSARTER_PKT].[Punktgeometri] | 

## Distribution Table: [OVERVAAGN_FUGLE_FL]
Extract one record per activity from Naturdatabasen that belongs to the Program "Overvågning af fugle" and is a polygon geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:OVERVAAGN_FUGLE_FL&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:OVERVAAGN_FUGLE_FL&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[OVERVAAGN_FUGLE_FL].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[OVERVAAGN_FUGLE_FL].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[OVERVAAGN_FUGLE_FL].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[OVERVAAGN_FUGLE_FL].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[OVERVAAGN_FUGLE_FL].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[OVERVAAGN_FUGLE_FL].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[OVERVAAGN_FUGLE_FL].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[OVERVAAGN_FUGLE_FL].[StedNavn] | 
| Program | nvarchar(128)| [dbo].[OVERVAAGN_FUGLE_FL].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[OVERVAAGN_FUGLE_FL].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[OVERVAAGN_FUGLE_FL].[KSStatus] | 
| Godkendt | bit | [dbo].[OVERVAAGN_FUGLE_FL].[Godkendt] | 
| Fladegeometri | geometry | [dbo].[OVERVAAGN_FUGLE_FL].[Fladegeometri] | 

## Distribution Table: [OVERVAAGN_FUGLE_PKT]
Extract one record per activity from Naturdatabasen that belongs to the Program "Overvågning af fugle" and is a point geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:OVERVAAGN_FUGLE_PKT&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:OVERVAAGN_FUGLE_PKT&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[OVERVAAGN_FUGLE_PKT].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[OVERVAAGN_FUGLE_PKT].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[OVERVAAGN_FUGLE_PKT].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[OVERVAAGN_FUGLE_PKT].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[OVERVAAGN_FUGLE_PKT].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[OVERVAAGN_FUGLE_PKT].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[OVERVAAGN_FUGLE_PKT].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[OVERVAAGN_FUGLE_PKT].[StedNavn] | 
| Program | nvarchar(64)| [dbo].[OVERVAAGN_FUGLE_PKT].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[OVERVAAGN_FUGLE_PKT].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[OVERVAAGN_FUGLE_PKT].[KSStatus] | 
| Godkendt | bit | [dbo].[OVERVAAGN_FUGLE_PKT].[Godkendt] | 
| Punktgeometri | geometry | [dbo].[OVERVAAGN_FUGLE_PKT].[Punktgeometri] | 

## Distribution Table: [OVERVAAGN_FUGLE_LN]
Extract one record per activity from Naturdatabasen that belongs to the Program "Overvågning af fugle" and is a line geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:OVERVAAGN_FUGLE_LN&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:OVERVAAGN_FUGLE_LN&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[OVERVAAGN_FUGLE_LN].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[OVERVAAGN_FUGLE_LN].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[OVERVAAGN_FUGLE_LN].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[OVERVAAGN_FUGLE_LN].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[OVERVAAGN_FUGLE_LN].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[OVERVAAGN_FUGLE_LN].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[OVERVAAGN_FUGLE_LN].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[OVERVAAGN_FUGLE_LN].[StedNavn] | 
| Program | nvarchar(128)| [dbo].[OVERVAAGN_FUGLE_LN].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[OVERVAAGN_FUGLE_LN].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[OVERVAAGN_FUGLE_LN].[KSStatus] | 
| Godkendt | bit | [dbo].[OVERVAAGN_FUGLE_LN].[Godkendt] | 
| Linjegeometri | geometry | [dbo].[OVERVAAGN_FUGLE_LN].[Linjegeometri] | 

## Distribution Table: [OVERVAAGN_NATURTYPER_FL]
Extract one record per activity from Naturdatabasen that belongs to the Program "Overvågning af naturtyper" and is a polygon geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:OVERVAAGN_NATURTYPER_FL&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:OVERVAAGN_NATURTYPER_FL&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[OVERVAAGN_NATURTYPER_FL].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[OVERVAAGN_NATURTYPER_FL].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[OVERVAAGN_NATURTYPER_FL].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[OVERVAAGN_NATURTYPER_FL].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[OVERVAAGN_NATURTYPER_FL].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[OVERVAAGN_NATURTYPER_FL].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[OVERVAAGN_NATURTYPER_FL].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[OVERVAAGN_NATURTYPER_FL].[StedNavn] | 
| Program | nvarchar(128)| [dbo].[OVERVAAGN_NATURTYPER_FL].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[OVERVAAGN_NATURTYPER_FL].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[OVERVAAGN_NATURTYPER_FL].[KSStatus] | 
| Godkendt | bit | [dbo].[OVERVAAGN_NATURTYPER_FL].[Godkendt] | 
| Fladegeometri | geometry | [dbo].[OVERVAAGN_NATURTYPER_FL].[Fladegeometri] | 
| Naturtype | nvarchar(250) | [dbo].[OVERVAAGN_NATURTYPER_FL].[Naturtype ] | 

## Distribution Table: [OVERVAAGN_NATURTYPER_PKT]
Extract one record per activity from Naturdatabasen that belongs to the Program "Overvågning af naturtyper" and is a point geometry.

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:OVERVAAGN_NATURTYPER_PKT&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:OVERVAAGN_NATURTYPER_PKT&CQL_Filter=OpdateretDato%3E=2024-10-03T00:00:00Z

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[OVERVAAGN_NATURTYPER_PKT].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[OVERVAAGN_NATURTYPER_PKT].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[OVERVAAGN_NATURTYPER_PKT].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[OVERVAAGN_NATURTYPER_PKT].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[OVERVAAGN_NATURTYPER_PKT].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[OVERVAAGN_NATURTYPER_PKT].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[OVERVAAGN_NATURTYPER_PKT].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[OVERVAAGN_NATURTYPER_PKT].[StedNavn] | 
| Program | nvarchar(64)| [dbo].[OVERVAAGN_NATURTYPER_PKT].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[OVERVAAGN_NATURTYPER_PKT].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[OVERVAAGN_NATURTYPER_PKT].[KSStatus] | 
| Godkendt | bit | [dbo].[OVERVAAGN_NATURTYPER_PKT].[Godkendt] | 
| Punktgeometri | geometry | [dbo].[OVERVAAGN_NATURTYPER_PKT].[Punktgeometri] | 
| Naturtype | nvarchar(250) | [dbo].[OVERVAAGN_NATURTYPER_PKT].[Naturtype ] | 

## Distribution View: [Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer]
This view gets data from 2 the two tables: KORTLAEG_NATURTYPER_FL (Startdato >= '2016-01-01' AND Startdato <= '2017-12-31') and KORTLAEG_NATURTYPER_PKT (Startdato >= '2016-01-01' AND Startdato <= '2017-12-31') where Aktivitetstype like 'Skovnaturtyper (2016-)' AND AnsvarligInstitutionCVR=25798376 AND Indsamlingsformal='Andre myndighedsdata' AND Naturtype = '4 - §25 Skov' AND [P25-noeglepunkt] IS NOT NULL

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:NATURMAESSIGT_SAERLIG_VAERDIFULD_SKOV_2016_2017_OFFENTLIGE_AREALER&CQL_Filter=OpdateretDato%3E=2020-10-03T00:00:00

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[StedNavn] | 
| Program | nvarchar(128)| [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[KSStatus] | 
| Godkendt | bit | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[Godkendt] | 
| Geometri | geometry | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[Geometri] | 
| Naturtype | nvarchar(250) | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[Naturtype] | 
| ArealandelPct | float | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[ArealandelPct] | 
| NaturTilstandsIndeks | float | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[NaturTilstandsIndeks] | 
| StrukturIndeks | float | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[StrukturIndeks] | 
| ArtsIndeks | float | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[ArtsIndeks] | 
| Stjernearter1 | int | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[Stjernearter1] | 
| Stjernearter2 | int | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[Stjernearter2] | 
| Problemarter | int | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[Problemarter] | 
| P25-noeglepunkt | nvarchar(250) | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2016_2017_Offentlige_Arealer].[P25-noeglepunkt] | 

## Distribution View: [Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer]
This view gets data from 2 the two tables: KORTLAEG_NATURTYPER_FL (Startdato >= '2021-01-01' AND Startdato <= '2024-12-31') and KORTLAEG_NATURTYPER_PKT (Startdato >= '2021-01-01' AND Startdato <= '2024-12-31') where Aktivitetstype like 'Skovnaturtyper (2016-)' AND AnsvarligInstitutionCVR=25798376 AND Indsamlingsformal='Andre myndighedsdata' AND Naturtype = '4 - §25 Skov' AND [P25-noeglepunkt] IS NOT NULL

### WFS example of data
https://naturdatabasen.miljoeportal.dk/dist/geo/wfs?&request=describeFeatureType&service=WFS&typeName=nature_ws:Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer&version=2.0.0
https://naturdatabasen.miljoeportal.dk/dist/geo/wms?request=GetFeature&service=WFS&version=1.0.0&Typename=nature_ws:NATURMAESSIGT_SAERLIG_VAERDIFULD_SKOV_2022_2024_PRIVATE_AREALER&CQL_Filter=OpdateretDato%3E=2020-10-03T00:00:00

### Columns

| Name | Type | Data source |  
| --- | --- | --- | 
| AktivitetsID | int | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[AktivitetsID]| 
| OpdateretDato | datetime | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[OpdateretDato] | 
| Link | nvarchar(250)| [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[Link] | 
| Indsamlingsformal | nvarchar(64) | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[Indsamlingsformal] | 
| AnsvarligInstitution | nvarchar(64) | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[AnsvarligInstitution] | 
| AnsvarligInstitutionCVR | int | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[AnsvarligInstitutionCVR] | 
| StartDato | datetime | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[StartDato] | 
| StedNavn | nvarchar(100) | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[StedNavn] | 
| Program | nvarchar(128)| [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[Program] | 
| AktivitetsType | nvarchar(128) | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[AktivitetsType] | 
| KSStatus | nvarchar(100) | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[KSStatus] | 
| Godkendt | bit | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[Godkendt] | 
| Geometri | geometry | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[Geometri] | 
| Naturtype | nvarchar(250) | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[Naturtype] | 
| ArealandelPct | float | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[ArealandelPct] | 
| NaturTilstandsIndeks | float | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[NaturTilstandsIndeks] | 
| StrukturIndeks | float | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[StrukturIndeks] | 
| ArtsIndeks | float | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[ArtsIndeks] | 
| Stjernearter1 | int | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[Stjernearter1] | 
| Stjernearter2 | int | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[Stjernearter2] | 
| Problemarter | int | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[Problemarter] | 
| P25-noeglepunkt | nvarchar(250) | [dbo].[Naturmaessigt_Saerlig_Vaerdifuld_Skov_2022_2024_Private_Arealer].[P25-noeglepunkt] | 