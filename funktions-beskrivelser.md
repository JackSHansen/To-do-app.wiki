# Landing page
start med at hente data fra brugerens local storrage med data navne
efter at dataen er hentet skal dataen sendes videre til behandling
hvis der ikke er nogle data fra brugeren skal der oprettes et tomt data set som bliver sendt vedere 

under data behandlingen skal dataen gemmes hvis der er noget 
data behandlingen skal sende data fra brugeren videre til en event listener som bygger i domænet ud fra den givene data
hvis der modtages et tomt sæt data skal dataen vidersendes til en event listener som er klar til at få data til at kunne begynde at bygge i domænet 

efter at eventlisteneren har modtaget data fra data behandlingen skal det bygge lister der matcher dataen som er blevet givet og gemme igen så der nu er bygget en liste 








# tilføjelse af ny liste

starter med at hente data fra brugerens local storrage med data navne
hvis der ikke er data skal der oprettes et tomt data sæt 
dataen skal sendes videre til data behandling 

i data behandlingen bliver dataen gemt 
det tomme data sæt bliver sendt videre til en event listener som er klar til at starte en ny liste

event listener er klar til at åbne en modal efter et klik på knappen til at starte en ny listener 
efter at der er blevet klikket på knappen til at tilføje en liste skal event listeneren videre sende så der bliver bygget en modal med 2 felter et til titlen af listen og et hvor der kan tilføjet brød tekst til listen
der skal også bygges to knapper i bunden af modalen en knap til at gemme det data der er blevet givt af brugeren og en knap til at fortryde valgen og lukke modalen uden at gemme på noget data
efter at der er blevet givet data og blevet trykket på knappen gem skal en event listener nu gemme alt den givende data i local storrage hos brugeren 
når dette er gjordt skal modalen lukke efter trykket på en af de to valgte knapper 





# Dark mode / Light mode

starter med at hente data fra brugerens local storrage med data navne
dataen vil blive sendt videre til data behandling 

dataen bliver gemt i data behandlingen 
hvis der er data fra brugeren der viser at han/hun har tagen et valg tidligere vil dette sendes videre til en event listener som vil benytte sig af denne data
hvis dataen er tom vil det blive sendt videre til en event listener som vil benytte standard 

efter eventlisteneren har modtaget data vil den benytte dataen til at vælge mellem dark mode og light mode 





# menu
starter med at hente data fra brugerens local storrage med data navne 
dataen bliver sendt videre til data behandling 

dataen bliver gemt 
dataen der er modtaget bliver sendt videre til en event listener som bygger menuen ud fra den givende data

efter at event listeneren har bygget menuen bygger en anden event listener nu punkter og knapper i menuen 








# redigering, sletnig og afmærkning af lister 

starter med at hente data fra brugerens local storrage med data navne 
dataen bliver sendt videre til data behandling 

dataen bliver gemt 
data behandlingen sender nu data modtaget ud til redigering, sletning og afmærkning punkterne på listerne 

redigerings knappen har en event listener som lytter efter hvornår der bliver trykket på knappen hvor efter der bliver bygget en modal 
modalen har 2 felter og 2 knapper 
et felt er til titlen det andet felt er til brødteksten hvor i man kan redigere både titlen og brød teksten 
der er en knap til at gemme og der er en knap til at fortryde 
der er en event listener som lytter til gem knappen og som redigere og gemmer ny data 
der er en event listener som lytter til fortryd knappen som fjerner redigeret data og sørger for det er den gamle data som stadig forbliver gemt i listen 
efter der bliver trykket på en af de to knapper så vil modalen blive lukket 
der er en event listener som lytter på om der bliver trykket på det x der er i højre hjørne af modalen og som lukker modalen uden ændringer 


sletnings knappen 
der er en event listener som lytter på om der bliver trykket på papirskurvs knappen 
efter der bliver trykket på knappen vil en lille modal åbne sig med 2 knapper 
der er en event listener for begge knapper som lytter om der bliver klippet på knappen 
en lytter til en ja knap og en lytter til en nej knap 
der er en lille tekst over knapperne som spørg om brugeren er sikker på om de vil slette deres liste 
bliver der trykket ja vil modalen lukke og listens data vil blive fjernet hvis der bliver trykket på nej vil modalen lukke og listen vil forblive som før 


afmærknings knappen 

til venstre i listen er der et hvidt felt hvor brugeren kan trykke når de er færdige med opgaven 
en event listner vil lytte om der bliver trykket på denne knap og hvis der bliver trykket vil knappen ændre farve for at indikere at opgaven er færdig 
bliver der trykket på knappen igen vil den igen blive hvid hvis brugeren har trykket på knappen ved et uheld ville han/hun kunne stille det som værende ikke gennemført 
