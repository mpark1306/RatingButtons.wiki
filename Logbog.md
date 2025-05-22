### Dag 1 (d. 20-05-2025)
Her til morgen blev vi kastet ud i opgaven, fik udstyret i hænderne og gik straks i gang. Vi byggede fire separate kredsløb på breadboardet – ét for hver knap og én LED-farve – som alle er koblet til ESP32’ens digitale porte.

Undervejs ramte vi et bump: vores første kode fik pludselig alle lamper til at lyse på én gang, når vi trykkede på bare én knap. Efter en omgang fejlsøgning – fra at dobbelttjekke ledningsføringen over på breadboardet til at finjustere debounce-logikken – lykkedes det os endelig at få hver knap til kun at tænde sin egen LED. Nu kører systemet stabilt, og vi er klar til næste skridt!

### Dag 2 (21-5-2025)
Forsætte med arbejde videre på opgaven, som var at sætte det til at fungere med deep sleep.

Efter at vi havde sat deepsleep op i esp32 og fik den til at sende beskeder ud i konsolen fra den started til at den gik i deepsleep igen. Dog fik vi et problem, som var at den vågnede og tændte en led uden at vi overhovedet røre ved den, bare den mindste omkring ledningerne eller knapper tændte dem. Vi brugte meget af dagen på at troubleshoote og prøvede at fikse dette problem.


### Dag 3 (22-05-2025)
Vi fandt ud af den måde at vi havde sat det op gjorde at når en knap var i normal position var den high of nå man trykkede den ned så gik den i low mode. Vi prøvede at ændre på vores breadboard setup og efter et par forsøg fik vi det til at fungere.

Vi forsættede med at få mqtt til at køre, efter noget arbejde fik vi det til at fungere r og sende en package med svar på feedbacken og timestampen(tid og dato)