## There are four tables of interest to those wishing to analyse EMA data from the UNITI mHealth app:

* **answersheets:** which is the table that holds all EMA responses
* **Users**: This table holds the user ids and user names. The user names are important if you need to match the EMA data of users to the RCT/hospital data.
* **Questionnaires / questionnaire translations**: These tables should tell you the questionnaire_ID ↔ questionID mapping.
* **study_users**: this table says which userID is part of which study id. For UNITI ,this information is also encoded in the username. (the trailing .1, .2, .3 or .4 indicates the four study ids)
* **userhistories**: Maybe useful to those interested in the history of user EVENTS (questionnaire submitted, etc.).

A script exists to process only the TinnitusDiary questionnaire at the moment. Please check wiki on the TinDiary module for more info