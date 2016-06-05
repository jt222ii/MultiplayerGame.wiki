För att skapa kartor har jag använt mig utav: [Tiled](http://www.mapeditor.org/) och [Tiled2Unity](http://www.seanba.com/tiled2unity) för att snabbt och enkelt kunna skapa kartor med kollision.

Versionshantering har skett med git och github.

Testning har skett helt och hållet manuellt under hela projektets gång. 

Alla klasser som jag har skrivit är skrivet i C#. Inga andra installationer förutom unity ska krävas för att för att fortsätta arbeta på projektet. För att sköta multiplayer och networking så har jag använt mig utav Unitys egna [Unet](http://docs.unity3d.com/Manual/UNet.html). 

Eftersom jag har använt mig av Unet så kan det behövas att de som vill vidareutveckla spelet behöver registrera projektet på sitt unitykonto på https://unity3d.com/services/multiplayer detta kan även göras när man väl har projektet uppe i unity genom att klicka på services och välja Multiplayer. 

Spelet är uppbyggt så att det finns en scen som används offline (Main) och resterande är olika onlinescener för olika banor i spelet. 

Scripten ligger under script foldern: https://github.com/jt222ii/MultiplayerGame/tree/master/MultiplayerGame/Assets/Scripts 

###Main
Spelet har en offline scene vid namn "Main". Här sköts alla menyer och även anslutningen och hostning av/till spelrum. Signifikanta scriptfiler som används i main är:

**NetworkManagerHud_Custom.cs** - Här skapas alla knappar som gör anrop till och för menyerna och anslutning till server och server browser. Detta är det största med main-scenen. 

**InfoBox.cs** - sköter menyn för "Controls" - informationsrutan om hur man spelar. Det enda koden gör är en funktion för att gömma och en för att visa inforutan.


***

###Online scener

Spelets andra scener är de olika kartorna som kan spelas. Dessa är uppbyggda på samma sätt bara att det är olika kartor. De viktiga scriptfilerna som används här är:

**GameController.cs** - Det enda denna gör för tillfället är att kalla på respektive funktioner för att återställa spelarna till respektive spawn points efter att en timer har räknat ned efter att en av spelarna har dött. Letar upp spelarobjekten på spelplanen och sedan script filen "PlayerRespawnAndDeath" för att kalla på rätt funktioner.

**PlayerRespawnAndDeath.cs** - Ligger på spelarobjekten och sköter "respawn"-funktionen för att återställa spelarna till sina respektive spawnpunkter efter att någon har dött.

**CountDown.cs** - Sköter den visuella nedräkningen som visas när någon har dött.

**ProjectileScript.cs** - Sköter alla projektiler i spelet och har olika variabler för att ändra beteendet på projektilen som scriptet ligger på.

**PlayerController.cs** - sköter allt för spelaren. Rörelse, hopp, skjuta, vapen och dö. Mycket här använder sig av Rpc och Command funktioner för att det ska synkronisera med andra spelare.

**PointAtMouse.cs** - används av spelarens vapen och gör att vapnet siktar mot där musen är på skärmen. Synkroniserar även här vapnets rotation så att andra spelare ser det.