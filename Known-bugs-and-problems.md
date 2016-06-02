* Texture does not flip for the other player. Only locally when you turn the character. This is because the Command for flipping the texture does not sync. This is a minor problem and is not a priority

* There is a bit of lag between host and client. Need to do some optimizations

* On rare occasions the client can be disconnected without warning.

* When a player wins. It does not always sync to the clients. This will likely be fixed by editing the lose- and timer function.