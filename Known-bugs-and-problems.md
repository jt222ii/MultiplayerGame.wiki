* Texture does not flip for the other player. Only locally when you turn the character. This is because the Command for flipping the texture does not sync. This is a minor problem and is not a priority altough it does take away a bit of the graphic appeal.

* There is a bit of lag between host and client. Need to do some optimizations

* On rare occasions the client can be disconnected without warning. The cause is unknown. Probably some kind of desynchronization

* <strike>Client weapon seem to rotate towards the host as well</strike> fixades med en islocalplayer

* <strike>When a player wins. It does not always sync to the clients. This will likely be fixed by editing the lose- and timer function.</strike> this seems to be fixed. Fixed with Command and RPC functions