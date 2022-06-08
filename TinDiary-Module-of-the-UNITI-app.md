The raw data structure: [recommended]

EMA data

The answersheets table is semi-structured. It has the userID, questionnaireID and the timestamp, but because the database is designed to accept arbitrary mHealth applications, there is a single column answers that has a list of dictionaries where each dictionary has a key ‘label’ that tells you the question, and ‘value’ that tells you how that question was answered.

Format of the unstructured 'answers' column:

`[{"label":"loudness","collected_at":1618345938,"value":100}, `
`{"label":"cumberness","collected_at":1618345991,"value":11}, `
`{"collected_at":1618345998,"value":80,"label":"jawbone"},`
`{"collected_at":1618346040,"value":34,"label":"neck"},`
`{"collected_at":1618346047,"value":41,"label":"tin_day"},`
`{"label":"tin_cumber","collected_at":1618346053,"value":86},`
`{"value":27,"label":"tin_max","collected_at":1618346074},`
`{"label":"movement","value":37,"collected_at":1618346088},`
`{"value":90,"collected_at":1618346090,"label":"stress"},`
`{"value":100,"collected_at":1618346093,"label":"emotion"}]`

for the values:
`label,		collected_at,	value`
`loudness,	1618345938,	100`
`cumberness,	1618345991,	11`
`jawbone,	1618345998,	80`
`neck,		1618346040,	34`
`tin_day,	1618346047,	41`
`tin_cumber,	1618346053,	86`
`tin_max,	1618346074,	27`
`movement,	1618346088,	37`
`stress,		1618346090,	90`
`emotion,	1618346093,	100`


What processing code should do:
    1. Filter answersheets table for only one questionnaire. This is questionnaireID=17 for EMA data
    2. #Init setup, make one array for each unique ‘label’ value encountered in  ‘answers’ column
    3. For each row:
        3.1. For each dictionary of answers
            1.1. For each encountered ‘label’ value in the dict, append the ‘value’ column of the dict to the appropriately chosen array from step 2.

This code is available under the uniti data loader of this project