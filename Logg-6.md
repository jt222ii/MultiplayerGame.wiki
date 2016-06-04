Denna vecka ska det göras så att man kan fortsätta spela efter att en av spelarna har dött utan att man ska behöva skapa om spelet. En till bana ska läggas till. Egna menyer ska skapas. Teknisk dokumentation och tester ska läggas till.

**2016-06-01**

* Mycket arbete med att matchen ska starta om när någon dött. Blev nu en timer som räknar ner för att sedan resetta spelarna till sina spawn points. Partiklar som visar när en spelare är död. 

**2016-06-02**

* Fixat egna menyer istället för standard. Försökte göra en egen NetworkManager men fick inte alla funktioner att fungera så gjorde istället en nytt ui mot det som finns. Hittat en bugg med att det endast syns för båda att någon har vunnit om det är hosten som vinner. Inte om klienten vinner.

* Vidare undersökning visar att det syns inte på den som förlorat inte bara bugg för klienten. Verkar därmed inte som att det synkar över nätet. 

* När någon dör så är det nu syncat korrekt. 

**2016-06-03**

* En ny karta. Att göra en level select var svårare än vad jag trodde. Det fungerade bra när det kördes i editorn men menyn för levels följde inte med när man byggde spelet till en exe-fil. Fick kolla igenom build-loggen för att lista ut vad som kunde vara fel. Verkar som att ha olika scener i en array inte gillades så fick lösa det genom att för tillfället ha ett strängberoende och ha en array med scenernas namn. 

* Motståndaren är nu röd så att det är lättare att skilja dem åt.

* bakgrund och titel i huvudmenyn

* bytte från infinite jumps till endast double jump. Satte även en större kraft i hoppen

**2016-06-04**

* Fixat diverse mindre buggar med rotationer. Påbörjat teknisk dokumentation och skrivit testrapporter.
