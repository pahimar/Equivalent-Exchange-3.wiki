EE3 now has its own method for block protection. When a player attempts to do something in game (transmute/destroy a block with an EE3 power item/etc) the client sends a request to the server with all the info needed for the change. The server posts an event (ActionRequestEvent) that contains the change (ActionEvent).

Mods on the server have the opportunity to cancel the ActionRequestEvent which would prevent the change from happening. If the request event is not canceled, the ActionEvent is posted and the change occurs.

***

_**More documentation for this to come.**_