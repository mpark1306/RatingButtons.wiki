### Dag 1 (d. 20-05-2025)
Her til morgen blev vi kastet ud i opgaven, fik udstyret i hænderne og gik straks i gang. Vi byggede fire separate kredsløb på breadboardet – ét for hver knap og én for hver LED-farve – som alle er koblet til ESP32’ens digitale porte.

Undervejs stødte vi på et bump: Vores første kode fik pludselig alle lamper til at lyse på én gang, blot ved tryk på en enkelt knap. Efter en omgang grundig fejlsøgning – fra dobbelttjek af ledningsføringen på breadboardet til finjustering af debounce-logikken – lykkedes det os endelig at få hver knap til kun at tænde sin egen LED. Nu kører systemet stabilt, og vi er klar til næste skridt!

### Dag 2 (21-5-2025)
Vi fortsatte med at arbejde videre på opgaven, som gik ud på at få det til at fungere med deep sleep.

Efter at vi havde sat deep sleep op på ESP32 og fået den til at sende beskeder ud i konsollen fra opstart til den gik i deep sleep igen, opstod der dog et problem: Den vågnede og tændte en LED, uden at vi overhovedet rørte ved den – blot den mindste bevægelse omkring ledningerne eller knapperne kunne tænde den. Vi brugte en stor del af dagen på at fejlfinde og forsøge at løse dette problem.


### Dag 3 (22-05-2025)
Vi fandt ud af, at den måde, vi havde sat det op på, gjorde, at når en knap var i normal position, var den high, og når man trykkede den ned, gik den i low mode. Vi prøvede at ændre på vores breadboard-setup, og efter et par forsøg fik vi det til at fungere.

Vi fortsatte med at få MQTT til at køre. Efter noget arbejde fik vi det til at fungere og sende en pakke med svar på feedbacken samt et tidsstempel (tid og dato).