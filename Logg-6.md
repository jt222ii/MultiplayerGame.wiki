Denna vecka ska det göras så att man kan fortsätta spela efter att en av spelarna har dött utan att man ska behöva skapa om spelet. En till bana ska läggas till. Egna menyer ska skapas. Teknisk dokumentation och tester ska läggas till.

**2016-06-01**

* Mycket arbete med att matchen ska starta om när någon dött. Blev nu en timer som räknar ner för att sedan resetta spelarna till sina spawn points. Partiklar som visar när en spelare är död. 

**2016-06-02**

* Fixat egna menyer istället för standard. Försökte göra en egen NetworkManager men fick inte alla funktioner att fungera så gjorde istället en nytt ui mot det som finns. Hittat en bugg med att det endast syns för båda att någon har vunnit om det är hosten som vinner. Inte om klienten vinner.

* Vidare undersökning visar att det syns inte på den som förlorat inte bara bugg för klienten. Verkar därmed inte som att det synkar över nätet. 

* När någon dör så är det nu syncat korrekt. 