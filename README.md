# Pokéguessr

![Et oversiktsbilde over Pokéguessr.](/assets/images/overview.png)

## Beskrivelse

Dette er et lite spill der brukeren skal forsøke å gjette navnet på 18 Pokémon fra de to første generasjonene i spillet. Her tar vi inspirasjon fra lignende typer gjettespill som f.eks [Sporcle](https://www.sporcle.com) sine quizspill. Du kan selv endre på design og tematikk om du vil bruke spillet til noe annet, for eksempel som glosetester for barn eller en morsom quiz på julaften.

## Hva må gjøres?

Designet av siden er klart, men JavaScript-programmet mangler. I `scripts/script.js` ligger et array kalt `words` med alle ordene brukeren skal forsøke å gjette seg frem til, så du trenger ikke lage dette. Spillet fungerer på følgende måte:

- Programmet skal inneholde tomme bokser for hvert ord som skal gjettes. Dette er kodet som en `<ul id="guessed-words">` i HTML-fila. Når siden laster, skal du fylle denne med tomme `<li>`-elementer, ett for hvert ord i `words`-arrayet. Her må du på et vis holde styr på hvilket listeelement som "tilhører" hvilket ord, slik at når brukeren gjetter ordet fylles det inn i riktig boks!
- Når brukeren skriver i tekstfeltet, skal programmet sjekke om ordet som er skrevet inn finnes i `words`-arrayet. Dersom ordet finnes, skal programmet finne tilhørende `<li>`-element, fylle inn ordet som tekst, og sette på klassenavnet `correct`. Deretter skal tekstfeltet tømmes sånn at brukeren umiddelbart kan skrive inn et nytt ord.
- Når brukeren begynner å skrive i tekstfeltet, skal timeren til høyre for inputfeltet starte å gå. Du må lagre hvor mye tid brukeren skal ha på seg i en variabel, og når siden laster, bruker du denne variabelen til å bytte ut spørsmålstegnet i timeren. Deretter, for hvert sekund som går, skal timeren tikke nedover.
- Spillet kan avsluttes på to måter: enten at brukeren har gjettet alle ordene i arrayet, eller at timeren har tikket ned til 0. I begge tilfeller skal tekstfeltet disables slik at brukeren ikke kan skrive i det, og brukeren skal få opp en alertboks der det står om brukeren har vunnet eller tapt. 

## Hvordan går jeg frem?

Du står fritt til å programmere løsningen slik du vil, og det er mange måter å komme frem til et riktig svar på. I min løsning laget jeg tre funksjoner: `handleInput()`, `startTimer()` og `gameOver(userWon)`. Jeg brukte i tillegg `for`-løkker, `Array.findIndex()`, `document.createElement()` og `window.setInterval()`. Du kommer nok også til å få bruk for disse i den løsningen du lager. Du må også bruke event listeners og `document.querySelector()` eller lignende.