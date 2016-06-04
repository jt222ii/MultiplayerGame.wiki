###För scenen Main
Spelet har en offline scene vid namn "Main". Här sköts alla menyer och även anslutningen och hostning av/till spelrum. Signifikanta scriptfiler som används i main är:

**NetworkManagerHud_Custom.cs** - Här skapas alla knappar och calls till och för menyerna och anslutning till server, server browser etc. Detta är det största med main-scenen. 

**InfoBox.cs** - sköter menyn för "Controls" - informationsrutan om hur man spelar. Det enda koden gör är en funktion för att gömma och en för att visa inforutan.


***

###För resterande

Spelets andra scener är de olika kartorna som kan spelas. Dessa är uppbyggda på samma sätt bara att det är olika kartor. De viktiga scriptfilerna som används här är:

**GameController** - Det enda denna gör för tillfället är att kalla på respektive funktioner för att återställa spelarna till respektive spawn points efter att en timer har räknat ned efter att en av spelarna har dött. Letar upp spelarobjekten på spelplanen och sedan script filen "PlayerRespawnAndDeath" för att kalla på rätt funktioner.

**PlayerRespawnAndDeath** - Ligger på spelarobjekten och sköter "respawn"-funktionen för att återställa spelarna till sina respektive spawnpunkter efter att någon har dött.

**CountDown** - Sköter den visuella nedräkningen som visas när någon har dött.

**ProjectileScript** - Sköter alla projektiler i spelet och har olika variabler för att ändra beteendet på projektilen som scriptet ligger på.

**PlayerController** - sköter allt för spelaren. Rörelse, hopp, skjuta, vapen och dö. Mycket här använder sig av Rpc och Command funktioner för att det ska synkronisera med andra spelare.

**PointAtMouse** - används av spelarens vapen och gör att vapnet siktar mot där musen är på skärmen. Synkroniserar även här vapnets rotation så att andra spelare ser det.
