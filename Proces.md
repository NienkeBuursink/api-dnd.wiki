# Ideeën
Ik wil in ieder geval de D&D API gebruiken. En dan lijkt het me ook leuk om een API van Lord of the Rings erbij te gebruiken. Ik dacht zelf aan iets van een character creation, waar ik iets van view transitions gebruik om het karakter aan te passen.
 
Een tweede keuze was dat ik een kleine vlog van de karakters van Lord of the Rings maak, waar je op een kaartje van middle earth hun route kan volgen. 

Het leek me ook leuk om een combat scene te maken. Dat je tegen een monster moet vechten die je zelf kan uitkiezen.

Nog een idee is dat ik iets doe met de geolocation van de gebruiker, en dat je een race kan doen met de karakters van Lord of the rings. In D&D heb je namelijk per ras verschillende movement speed. Rafi kwam met het idee dat ik iets van een gyroscope kan toevoegen, dan is het wel alleen voor telefoon, maar ik denk toch dat iemand niet snel rent met een laptop. 


# 01-04-26
Vandaag was de intro van het vak, ik heb meteen al een paar leuke ideeën die ik samen zou willen voegen. We hebben een workshop van Astro gedaan. Dit was erg handig. Astro maakt templating heel toegankelijk om te gebruiken met niet te veel extra code. De terminal vond ik erg lastig. Ik merkte wel dat ik liever in de terminal van VSCode zelf werk, dat geeft me net even wat meer overzicht. 

Ik had de check-out met Julius. Ik heb vandaag veel onderzoek gedaan naar de content API's. Ik wil komende week dat de movement speed per ras verandert. En ik wil ook een beetje de geolocation API onderzoeken, om te kijken hoe specifiek de locatie gaat, en of deze kan updaten als de locatie verandert.


# Voortgang week 1
Tijdens de bespreking heb ik wat aanraders gekregen van Jad. Ik ga de volgende dingen gebruiken:
* GeoLocation API
* Screen Wake Lock API
* Using Web Workers
* Customizable Selects: https://css-tricks.com/abusing-customizable-selects/

Ik ga nu waarschijnlijk zelf een lijstje maken met de meest bekende karakters, zodat je niet door een hele lijst heen hoeft te scrollen. Ook heb ik nu een extra ideetje, want Eva die zei dat het misschien saai was, omdat je nooit van bepaalde karakters kan winnen in een race. Dus als ik tijd over heb, wil ik misschien tijdens het rennen een interface maken dat je spells kan doen richting het karakter tegen wie je rent.


# 08-04-26
We begonnen vandaag met een cursus over components in Astro. Ik vond het erg interessant en zag er echt het nut van in. Ik wil dit ook nog toe gaan passen in mijn eigen site. Misschien per karakter optie?

Na de cursus heb ik een lijstje gemaakt met de meest bekende karakters van Lord of the Rings. De API heeft alleen geen foto's die ik erbij toe kon voegen voor het visueel maken van de karakters. Ik heb dit eerst geprobeerd op te lossen met de Wikipedia content API, maar maar twee van de karakters gaven hiermee foto's, en het waren ook hele gekke fotos met een lage beeldkwaliteit. Daarom heb ik er toch voor gekozen om zelf afbeeldingen toe te voegen.
<img width="614" height="401" alt="wikipedia-api" src="https://github.com/user-attachments/assets/4ed55163-108f-4af6-9a26-31e8469becbf" /> <br>

Ik heb vandaag ook veel gedaan aan de styling van de website. Dit vond ik zelf erg belangrijk, omdat ik anders snel het overzicht kwijtraakte. Ik heb nog wat problemen met responsiveness en de hoogte van de body, maar dat ga ik morgen proberen op te lossen. Ook wil ik kijken of ik de movement speed kan toevoegen via de DnD API. Maja kwam nog met het idee om ook monsters toe te voegen. Je hebt namelijk in de DnD API daar ook een tabje over. Deze hebben ook weer movement speed, dus dan zou ik de draak Smaug ook bijvoorbeeld kunnen toevoegen. Ik had de checkout met Mila.


# 09-04-26
Ik heb vandaag geprobeerd de movement speed toe te voegen aan de karakters. Het is me een beetje gelukt, maar ik heb erg veel last van de hoeveelheid fetches die ik mag doen per 10 minuten van de LOTR API. Ik heb dit eerst proberen op te lossen met een button die handmatig de content fetched, maar dit werkte niet in combinatie met de server side javascript.. Uiteindelijk is het samen met Jad gelukt om in het astro.config.mjs bestand iets toe te voegen. Ook hebben de monsters van de DnD API nog geen movement speed, wat ik ook probeerde te doen. Het was niet een hele productieve dag vandaag helaas. Ik had de checkout met Jacco.


# Voortgang week 2
Ik heb vanochtend nog even de snelheid gefixt. Nu staat er bij elk karakter een snelheid in Km/H. Tijdens de bespreking heeft Jad laten zien hoe de Geolocation web API werkt. Het zag er redelijk simpel uit, dus ik denk dat ik daar volgende week niet veel problemen mee zal krijgen. Ook wil ik kijken of ik toch nog de characters in een select tag kan doen en die customizen, en met components werken zoals de  maar eerst wil ik de web APIs werkend maken.


# 16-04-26
Ik heb vandaag een tweede pagina gemaakt waar je per karakter andere informatie ziet. Als je op de 'start' knop op die pagina klikt, gaat het karakter met de bestemde snelheid de 'track' afleggen. De duration van de 'track' is voor hen de tijd die ze zouden doen over 100 meter lopen. Ik ben ook begonnen met de GeoLocation API. Deze gaat aan als de wedstrijd begint, en kijkt dan naar de locatie van het apparaat. Ik moet er nog voor zorgen dat deze update als de locatie verandert, en dat je dat ook visueel ziet updaten op je scherm. Maar daar ga ik volgende week aan werken.


# 22-04-26 
Vandaag hebben we de websites online gekregen met Render. Er waren veel errors en het heeft een hele tijd gekost om het echt online te kunnen zetten. Maar het is gelukt! Ook heb ik eindelijk een .env file met een key toegevoegd. Nu werkt ook de geolocation API! Je kan nu lezen hoeveel afstand de gebruiker heeft afgelegd, morgen wil ik ook een animatie maken zoals dat bij het karakter waartegen de gebruiker raced wordt gedaan (grapje dit is toch vandaag nog gelukt want het was niet heel veel moeite en makkie). Ook wil ik nog een reset dat als de race afgelopen is, er een soort popup is van wie er heeft gewonnen en dat je weer naar 0 meter gaat. Ik had de check-out met Lynn.


# 23-04-26
Ik heb vandaag de puntjes op de i gezet in de website. Ik heb nu aan het einde van de race een popup met wie er gewonnen heeft, en daarbij een knop waarop je kan klikken om opnieuw te beginnen. Na wat testen liep ik nog tegen een probleem aan: Als je als gebruiker de 100 meter had gehaald, ging het bolletje die je voortgang aangaf, verder dan die 100 meter, waardoor de hele website ging stretchen. Na een if-statement met boolean toe te voegen was dit snel opgelost. Als de race nu gespeeld is, stopt de tracker van de user. Ik had de check-out met Justin.
<br>
<img width="300" alt="tracker-problem" src="https://github.com/user-attachments/assets/fdfe24e7-837e-4b66-ad42-202e21301981" />


# Voortgang week 4
Na het voortgangsgesprek van deze week is er uitgekomen dat ik nog 1 ding moet aanpassen: Ik had eerst de popup voor tijdens het aftellen een div gemaakt. Deze hergebruik ik ook weer voor als de popup aan het einde van de race vertelt wie er gewonnen heeft. Dit kan ook met een <dialog> element in 'modal' modus: dialog.showModal(), maar het zou ook kunnen met een popover, dus ik moet even kijken wat voor mijn project handiger is om te gebruiken.


# Eindsprint
Ik heb uiteindelijk voor de dialog tag gekozen, aangezien deze meer accessible is en dan heb je geen div nodig. Ook is de javascript dan minimaal. Ik had nog een beetje moeite met het omzetten van de styling, maar uiteindelijk kwam ik op de ::backdrop selector, waardoor ik het volle scherm alsnog een soort 'overlay' geef. De detailpagina is nu ook responsive.
Als ik meer tijd had, had ik graag nog een gyroscope functie toegevoegd waarmee ik een paar van de spreuken van de DnD API, zou kunnen gebruiken om met bepaalde bewegingen van de telefoon, het karakter te verhinderen. Ook is er nog een kleine bug, dat als de gebruiker niet beweegt, er toch een klein beetje afstand op de teller wordt toegevoegd, ik had dit graag nog willen verbeteren als ik meer tijd had gehad.. 