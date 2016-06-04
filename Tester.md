Tester har skett vid varje build och hela tiden under utvecklingen av spelet. Däremot har dokumentationen av dessa tester inte hänt vilket är negativt. Följande är en slutgiltig testfas där allt ska testas. Allt kommer testas manuellt av mig då jag inte känner att jag har tid att lära mig och implementera enhets- och integrationstester för Unity-spel. Jag kommer också ta hjälp av en vän för att testa delar av multiplayern.

Problem och buggar som är kända finns under: [Known bugs and problems](https://github.com/jt222ii/MultiplayerGame/wiki/Known-bugs-and-problems)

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
|3.1|4|||||2016-06-04|
##4. Logik
|ID|Krav|Namn|Förväntat resultat|Verkligt resultat|Status|Datum|
|---|---|---|---|---|---|---|

