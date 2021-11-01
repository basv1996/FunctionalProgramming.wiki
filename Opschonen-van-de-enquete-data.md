In de aller eerste les van week 1 hebben de studenten van de tech track een enquete ingevuld. Deze enquete werd gehouden via een google formulier. Hier zijn verschillende [antwoorden](https://github.com/cmda-tt/course-21-22/blob/main/tech-track-dataset.json) uit gekomen. Ik heb voor mijn onderzoek de vraag ``"Wat is je oogkleur?"`` gekozen. De data in de dataset is now ruwe data.

![Ruwe dataset](https://github.com/basv1996/FunctionalProgramming/blob/main/wiki_Img/Dataset_raw.png)

## Opschonen

Ik heb eerst gekeken naar hoe de data aanwezig was in de kolom van de vraag. Hier kwam ik al snel achter dat er soms hoofdletter aanwezig waren, soms een streep en soms 2 kleuren waren gegeven. Deze waardes wou ik gaan opschonen. Dit heb ik gedaan door middel van verschillende functies op data los te gooien. Hiermee kon ik er voor zorgen dat de data 
* allemaal lowercase was
* geen spaties bevatte
* geen streepjes of andere rare tekens bevatte.

![Code cleaning raw data](https://github.com/basv1996/FunctionalProgramming/blob/main/wiki_Img/CodeCleaningRawData.png)