
|Uppgift|skattad tid|verklig tid|
|---|---|---|
|Läs på om alternativ för networking och Unet|||
|Påbörja implementation av unet|||
|Lokal multiplayer|||
|Total tid|||

Logg:


**2016-04-19**

* 3h - Pistolernas kulor studsar nu

* 2h - Kulorna började gå igenom väggar ibland. Nu fixat

* 1h - Kulorna studsar nu endast ett par gånger innan de de-spawnar.

**2016-04-20**

* 4h - läst på om unet

**2016-04-21**

* 2h - påbörjat lätt implementationen av multiplayer. Just nu kan man vara i ett rum för sig själv. Har inte kunnat testa om någon kan gå med. 

* 2h - man kan nu gå med i spel och en ny karaktär läggs till på hostens spel. Det är då två karaktärer per klient. Dock buggar det rörelser registreras inte på andra klienten samt båda karaktärerna styrs av båda klienterna lokalt. Det är som att det är singleplayer. Men en ny karaktär läggs till när man connectar vilket innebär att det är på rätt väg!

**2016-04-22**

* 5h - Har nu fixat så att karaktärerna är syncade och rör sig på varandras skärm. Har också efter mycket knep lyckats göra så att de kan byta vapen och skjuta. Hela spelet laggar just nu något fruktansvärt för den som inte är värd. Det måste fixas