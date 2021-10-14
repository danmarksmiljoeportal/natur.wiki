From the Identity Provider, each user will be issued a Claims Based Token. Within this token is a Claim Type with Roles that define the type of access that a user will get in the Web Service. Restrictions apply to how methods can be used as well as what response objects will be returned, given the roles that a user has. 

Any user wanting to use any method in the SOAP Web Service must have at least access to one role. 

In the following, we will present a general idea on the roles that exist and what they are used for. 

### Role: miljoe_natur_naturdata_sagsbehandler 

The role gives access to set the following change of Status for an Activity: 

* From 10 to 20 - ‘Send til indtastning afsluttet’ 

* From 20 to 30 - ‘Send til kvalitetssikring (KS)’ 

* From 20 to 10 - ‘Afvis til indtastning påbegyndt’ 

* From 30 to 10 - ‘Afvis til indtastning påbegyndt’ 

### Role: miljoe_natur_naturdata_sagsbehandler_KS / miljoe_natur_naturdata_QA / miljoe_natur_naturdata_MC / miljoe_natur_naturdata_FDC / miljoe_natur_ekstern_ks 

The role gives access to set the following change of Status for an Activity: 

* From 10 to 20 - ‘Send til indtastning afsluttet’ 

* From 20 to 30 - ‘Send til kvalitetssikring (KS)’ 

* From 30 to 100 - ‘Godkend data’ 

* From 20 to 10 - ‘Afvis til indtastning påbegyndt’ 

* From 30 to 10 - ‘Afvis til indtastning påbegyndt’ 

* From 100 to 10 - ‘Afvis til indtastning påbegyndt’ 

The reason that there are so many roles that do the same is simply to ensure a more smooth transition from v2 to v3 of the service. In the coming period the following roles should be deprecated: / miljoe_natur_naturdata_QA / miljoe_natur_naturdata_MC / miljoe_natur_naturdata_FDC / miljoe_natur_ekstern_ks 

### Role: miljoe_natur_indsamlingsformaal_kom 

This role gives access to set specific Purpose values when creating and updating Activities using the UpdateActivityByIdentifier method. Specifically: 

* Kommunal besigtigelse 

* Andre myndighedsdata 

* Øvrige data 

### Role: miljoe_natur_indsamlingsformaal_stat 

This role gives access to set specific Purpose values when creating and updating Activities using the UpdateActivityByIdentifier method. Specifically: 

* NOVANA 

* VVM-analyse 

* LIFE-projekt m.m. 

* Andre myndighedsdata 

* Øvrige data 

### Role: miljoe_natur_indsamlingsformaal_ekstern 

This role gives access to set specific Purpose values when creating and updating Activities using the UpdateActivityByIdentifier method. Specifically: 

* VVM-analyse 

* Øvrige data 