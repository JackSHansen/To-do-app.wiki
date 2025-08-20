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

redigerings knappen har en event listener som lytter efter hvornår der bliver 