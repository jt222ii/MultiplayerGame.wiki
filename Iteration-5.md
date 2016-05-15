|Uppgift|skattad tid|verklig tid|
|---|---|---|
|Fixa lagget|||
|Döda varandra|||
||||
|Total tid|||

Logg:


**2016-05-07**
* 4h - Lagget har blivit mindre men är fortfarande riktigt intrusivt för den som inte är host.
* 1h - bakgrundsbild
* 2h - fortsatt försök med lagget. Blir bättre och bättre men det är inte bra nog. Har också problem med rotation av vapnet mellan klienter.
* Rotation verkar fungera något... lite buggigt

**2016-05-10**
* 5h - Tog en paus från att åtgärda lagget och fixade så att man kan nu kan förstöra varandras spelobjekt genom att träffa dem med sitt vapen. Fick skriva om bullet och arrowscripten till ett enda skript. Verkar fungera som det ska men just nu finns det inte någon respawn eller restart.

**2016-05-15**
* 3h - Lagt till en ny spelarsprite som är animerad. Fungerar endast lokalt för tillfället.
* 5h - Att försöka få animationerna att synka har visat sig vara svårt. Först triggrar en spelare båda animationerna eller så triggar dem ingen alls. Har nu fått så att endast spelaren i sig kan trigga sina egna animationer och de visas **oftast** för den andra också. Eftersom den ibland inte visas och det smålaggar lite så är det inte klart ännu.