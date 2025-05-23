# Projektet

Projektet omhandler et “rating”-knappanel med tilhørende lysdioder (LED’er), som kan opsættes hos en kunde for at måle brugertilfredsheden.

---

### Vores overvejelser

#### Tidsopsætning

Da der er mange varierede kundebaser og målgrupper med forskelligt antal kunder, der forlader butikkerne ad gangen, og med varierende tidsintervaller mellem hver kunde, mente vi, at en tidsopsætning på 10 sekunder var passende, da vi ikke er låst til en bestemt målgruppe. I princippet kunne man sætte tidsopsætningen til 2–3 sekunder før deep sleep i et strømbesparende perspektiv, men det ville gøre debugging og fejlsøgning en smule mere besværlig.

---
#### Signalhåndtering

Opsætningen af forbindelsen til MQTT-serveren kan gøres på flere måder: enten ved at forbinde, når vi er klar til at sende payload’en, eller straks når enheden vågner. Begge løsninger er acceptable, men vi har valgt at forbinde ved wake-up. I fremtiden kunne det måske reducere forsinkelsen at forbinde først, når payload’en skal afsendes.

---
#### EzButton eller egen implementering

Vi kan vælge at benytte ezButton-biblioteket eller selv implementere knaplogikken. EzButton har indbygget debouncing, er let at bruge og stabilt, men er også mere hukommelseskrævende (og dermed øget strømforbrug) og mindre fleksibelt kodemæssigt. Ved at opbygge vores egen logik får vi mere kontrol og fleksibilitet, men øger kompleksiteten i debugging. Vi har derfor besluttet at ofre det ekstra strøm- og pladsforbrug på ezButton, da det gør udviklingsprocessen nemmere at håndtere.

---
#### NTP-formattering

NTP-tidsstempler kan gemmes i “raw”-format eller formateres for bedre læsbarhed i MongoDB. Vi har valgt at formatere dem.