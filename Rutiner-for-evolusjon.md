## Endringsbehov

Kravene vi har opplevd har vært et resultat av ukentlige møter og akseptansetesting med produkteier. Kravene dokumenteres i et google sheet, før vi på sprint-planning møte i detalj går igjennom hvilke som skal prioriteres for denne sprinten. Dette er en variant av modellen for software evolusjonsprosessen i Sommerville. Kravene som prioriteres blir lagt til en oppdatert release-plan. Prioritet og tidsestimat kommer vi frem til gjennom Planning-poker og kundesamtaler. Vi anbefaler å fortsette med disse rutinene.

## Kodeendring
Prosjektet har en open-source [MIT-lisens](https://gitlab.stud.idi.ntnu.no/tdt4140-2020/42/-/blob/master/LICENSE). Dette gjør at eksterne utviklere kan klone repoet, gjøre endringer lokalt i en ny branch og lage en merge-request. Vi vil anbefale å ha en dedikert ansvarsperson som godkjenner/underkjenner eksterne merge-requests, dersom prosjektet forblir open-source.

Vi har benyttet oss av kodestandarden PEP8 for Python i backend. Hensikten til hver funksjon er kommentert. All kode er modifisert gjennom verktøyet Prettier. Strukturen i GitLab er oversiktlig og gjør det enkelt for eksterne utviklere å sette seg inn i koden og produktet. Vi anbefaler fremtidige utviklere å benytte seg av våre formater.


## Samarbeid med produkteier
Produkteier er godt kjent med og har aksept for teamets rutiner. Gruppen har tatt utgangspunkt i arbeidsmetodikken Scrum, og produkteier har deltatt jevnlig på møtene. Gruppens planer for videre utvikling kan sees i [product roadmap.](Product roadmap)

## Releaseprosessen
Prosjektet befinner seg nå i Development-fasen. Vi har så langt benyttet oss av delvis CI der utviklerne har committed jevnlig. Testingen av ny kode har ikke skjedd automatisk, men gjennom hovedsakelig brukertesting. For hver sprint har vi hatt en development branch som merges til master etter hver sprint. Denne har branches til hver brukerhistorie.

Etter at de to sprintmålene i [product roadmapet](Product roadmap) er nådd, vil vi anbefale å gå over til systemtesting-fasen, for så å gå videre til release-fasen. 
 

I fremtiden vil vi anbefale å implementere automatisk CI og CD. Forslag CD:
1. Sette opp webhooks på GitLab-repoet som trigger når man merger inn til master
2. Production server blir varslet om endringen via webhooks og henter den nye koden fra GitLab
3. Django blir startet på nytt på serveren




## Tredjepartskoder
Valget om å benytte seg av en stack med React + Django ble drøftet gjennom analyse i forstudie. Vi har ikke benyttet oss av noe uvanlig programmeringsdialekt eller konvensjoner utenom det standardiserte. Dersom en tredjepartskomponent oppdateres slik at den ikke lenger er kompatibel, må produktet oppdateres for å tilpasse seg dette.

| Tredjepartskode | Funksjon | Avhengighet |
| ------ | ------ | ------ |
| Django 3.0.4 | Nettsidens backend | Nettsiden blir ufunksjonell |
| Django restframework | Lager en API som kan kommuniseres med | Kan ikke kommunisere med backend |
| Axios | Sender http-meldinger til backend | Kan ikke kommunisere med backend |
| Django-cors-headers | Gir brukere tilgang til databasen | Nettsiden blir ufunksjonell |
| Google maps API | Nettsidens kartfunksjon | Kartfunksjonen kan bli ufunksjonell |



## Videre utvikling
Produkteier har ikke gitt noe inntrykk av at produktet skal integreres med andre databaser eller produkter. Hvis dette skulle være ønskelig i fremtiden tilbyr Django [metoder](https://docs.djangoproject.com/en/3.0/howto/legacy-databases/) og verktøy for integrasjon med eksisterende databaser. Dette gjør det enkelt å kombinere produktet med nye eller eksisterende databaser. Kildekoden vår ligger fritt ute til å brukes, og kunden kan dermed lett kombinere koden vår med andre produkter.