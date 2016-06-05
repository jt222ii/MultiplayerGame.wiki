Tester har skett vid varje build och hela tiden under utvecklingen av spelet. Däremot har dokumentationen av dessa tester inte hänt vilket är negativt. Följande är från en slutgiltig testfas där allt ska testas. Allt har testats manuellt av mig då jag inte känner att jag har tid att lära mig och implementera enhets- och integrationstester för Unity-spel. Jag kommer också ta hjälp av en vän för att testa delar av multiplayern.

Problem och buggar som är kända finns under: [Known bugs and problems](https://github.com/jt222ii/MultiplayerGame/wiki/Known-bugs-and-problems)

Kraven finns på [Baskrav](https://github.com/jt222ii/MultiplayerGame/wiki/Baskrav)

##1. Meny
|ID|Krav|Namn|Förväntat resultat|Verkligt resultat|Status|Datum|
|---|---|---|---|---|---|---|
|1.1|5|Lan host|Spelaren skickas till spelarplanen|Spelaren skickas till spelarplanen|fungerar|2016-06-04|
|1.2|5|Change map|Klickar spelaren på "StoneFort" eller "GrassMap" så ska texten "Chosen map" ändras utifrån vad de har valt|texten ändras som det ska|fungerar|2016-06-04|
|1.3|5|Lan client|Trycker spelaren på lan client så ska spelet försöka ansluta sig till ett LAN spel. |Spelet försöker ansluta spelaren till LAN-spel. Finns det ett så kommer spelaren in i spelet||2016-06-04|
|1.4|5|Enable matchmaker|Vid tryck av enable matchmaker ska en ny meny komma upp med knappar för att skapa online multiplayer spel|Nya menyn kommer upp som den ska|fungerar|2016-06-04|
|1.5|5|Disable match maker|Disable matchmaker ska återgå till huvudmenyn|spelaren kommer tillbaka till huvudmenyn|fungerar|2016-06-04|
|1.6|5|Create internet match|Spelaren skickas in i ett spel med rumsnamnet som specificerat av spelaren|Spelaren kommer in i ett spel med den valda kartan och rumsnamnet|Fungerar|2016-06-04|
|1.7|5|Find internet match|En lista på existerande spel visas|spel som är aktiva visas på listan|fungerar|2016-06-04|
|1.8|5|Controls|En inforuta med information om styrning bör komma upp|En inforuta med information om styrning syns|fungerar|2016-06-04|

##2. Styrning
|ID|Krav|Namn|Förväntat resultat|Verkligt resultat|Status|Datum|
|---|---|---|---|---|---|---|
|2.1|4|WASD-styrning|Spelaren ska kunna gå höger och vänster med A och D|spelaren kan gå höger och vänster med a och d|fungerar|2016-06-04|
|2.2|4|Hopp|Spelaren ska kunna hoppa med space|spelaren hoppar om han trycker space|fungerar|2016-06-04|
|2.3|4|Dubbelhopp|om spelaren trycker på space än en gång efter att ha hoppat så ska spelaren kunna hoppa en gång till i luften|Dubbelhopp fungerar och spelaren kan hoppa en gång i luften efter att ha hoppat från marken|fungerar|2016-06-04|
|2.4|4|Sikta|spelarens vapen ska peka mot spelarens mus|spelarens vapen pekar mot musen|fungerar|2016-06-04|
|2.5|4|skjuta|spelarens vapen ska skjuta mot muspekaren om spelaren trycker på vänsterklick|vapnet skjuter åt rätt håll|fungerar|2016-06-04|
|2.6|4|byta vapen|genom att trycka på 1-9(1-2 just nu för endast två vapen finns) så ska spelaren kunna byta vapen|vapen byts korrekt|fungerar|2016-06-04|


##3. Nätverk och synkning
|ID|Krav|Namn|Förväntat resultat|Verkligt resultat|Status|Datum|
|---|---|---|---|---|---|---|
|3.1|3|connected|Spelarna ser varandra efter att ha gått med i samma spel|spelarna ser varandra|fungerar|2016-06-04|
|3.2|3|Rörelser och skjut|Spelarna ser varandras position och projektiler från vapen|Projektilerna syns och det gör även spelarnas positioner. Rörelserna syns.|fungerar|2016-06-04|
|3.3|3|död |Dör en spelare ska detta synas för båda spelarna|Den som dör börjar "blöda" för båda spelarna och en timer som räknar ner kommer upp för båda|fungerar|2016-06-04|
|3.4|3|Reset|Efter en spelares död så ska båda spelarna efter en timer återgå till en spawnpoint var|Spelarna resettas till respektive spawn positioner|fungerar|2016-06-04|
|3.5|3|Animationer|Spelarobjektens animationer ska synas|Animationerna fungerar men funktionen som ska flippa texturen åt det håll de springer syns bara för den lokala spelaren. Det synkas inte över klienter.|fungerar till viss del|2016-06-04|
|3.6|3|Olika kartor|Den karta som hosten valt genom att klicka på "StoneFort" eller "GrassMap" ska vara den bana som startas när ett game hostas|Rätt karta spelas|fungerar|2016-06-04|
|3.7|7|Serverbrowser|om en spelare har tryckt på "Enable matchmaker" och skapat ett spel ska en annan spelare kunna ser matchen och gå med i matchen för att spela|Tillgängliga matcher syns och går att gå med i för att spela|fungerar|2016-06-04|

##4. Logik
|ID|Krav|Namn|Förväntat resultat|Verkligt resultat|Status|Datum|
|---|---|---|---|---|---|---|
|4.1|6|Spelare ska kunna dö|En spelare ska dö om en fiendes projektil träffar dem|spelaren dör|fungerar|2016-06-04|
|4.2|6|Meddelande|Meddelande ska kommer upp på skärmen som säger att någon har vunnit/förlorat|Meddelandet kommer upp som det ska|fungerar|2016-06-04|

