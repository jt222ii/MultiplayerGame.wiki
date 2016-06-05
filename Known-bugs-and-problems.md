* Texture does not flip for the other player. Only locally when you turn the character. This is because the Command for flipping the texture does not sync. This is a minor problem and is not a priority altough it does take away a bit of the graphic appeal.

* There is a bit of lag between host and client. Need to do some optimizations. This lag is heavily reduced if the host has a fast internet connection. The biggest problem with the lag at the moment is that when you swap weapons while moving as a client the weapon will spawn a bit off and not exactly where it is supposed to.

* On rare occasions the client can be disconnected without warning. The cause is unknown. Probably some kind of desynchronization

* <strike>Client weapon seem to rotate towards the host as well</strike> fixed with islocalplayer

* <strike>When a player wins. It does not always sync to the clients. This will likely be fixed by editing the lose- and timer function.</strike> this seems to be fixed. Fixed with Command and RPC functions