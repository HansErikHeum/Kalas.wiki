## Arkitekturskisse

![Skjermbilde_2020-03-01_kl._14.40.34](uploads/619f11b27f0cde751061ef400c8e0927/Skjermbilde_2020-03-01_kl._14.40.34.png)

Over ser vi physicalview som viser at produktet hovedsakelig består av to programmeringsspråk. Javascript med react på klientsiden og python med django på backend serversiden, som bruker SQLite som databasespråk. Kommunikasjonen via disse nodene foregår over http og port 8000 som default.

![Skjermbilde_2020-04-08_kl._12.08.40](uploads/9ee1c9e936824fd9f4009764f0a95163/Skjermbilde_2020-04-08_kl._12.08.40.png)

I developmentviewet ser man at det er skrevet en restful API ved hjelp av django rest framework rammeverket for å få kommunikasjon mellom partene. Prosjektet bruker også den innebygde Django admin-nettsiden for admin aksess til databasen. 

## Testing av kode

Det ble gjennomført en variasjon av alpha- og akseptansetesting. Etter diskusjon i gruppen ble vi enige om å prioritere ny funksjonalitet fremfor utvikling av tester. Som et resultat av dette er det store deler av koden som ikke er dekket av tester. Produktet har derimot blitt testet sammen med kunden, og dette har fjernet de største feilene. Grunnet manglende tester er det mulig at det fortsatt finnes bugs i koden som ikke er oppdaget.

### Oversikt over implementerte tester

##### Backend
Ingen tester

##### Frontend
Borst.js - tester om spørsmålene er i riktig state og henting av nytt spørsmål fra databasen fungerer.

## Tester som burde implementeres

Vi vil anbefale nye utviklere å prioritere å lage tester i backend. Der er det viktig funksjonalitet som ikke har blitt testet. Frontend er enklere å teste gjennom alfa/akseptansetesting.

#### Backend

##### Views.py
Å utvikle tester til views er noe gruppen ser på som svært viktig. Dette kommer av at views tar inn variabler sendt inn av brukeren for så å enten lagre informasjonen i databasen og/eller gi en korrekt respons tilbake til frontend. Ved feil i views-klassene kan det føre til feil lagring i databasen som kan være vanskelig å oppdage under akseptansetesting, og bør derfor ha skrevne tester.

##### Models.py
Models er databasen sine tabeller og er derfor en av de mest sentrale komponentene i produktet. Det er viktig å være sikker på at både modellene lagrer informasjonen i databasen på riktig måte og at sletting fungerer som forventet. Disse testene bør sjekke oppretting, sletting og redigering av kalas, samt at modellene er korrekte.

##### Serializers.py
Serializers tar inn variablene fra views og setter dem inn i databasen. Disse er mindre viktige å teste ettersom detfor det meste er brukt innebygde klasser fra Django.

#### Frontend

##### Register.js og LogIn.js
Register.js og LogIn.js er sider som tar i mot informasjon om et Kalas, og verifiserer om informasjonen som blir skrevet i tekstfeltene imøtekommer kravene, f.eks. at et passord er minst 6 tegn langt. Det er viktig å teste at disse kravene blir holdt, og at variabler og states lagrer riktige verdier og oppdaterer seg.

##### LoggedIn.js
LoggedIn.js viser all informasjonen om et Kalas i tillegg til andre Kalas i nærheten på et kart. Det er derfor essensielt for webapplikasjoner at denne informasjonen vises, og er korrekt.