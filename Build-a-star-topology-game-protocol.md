build a star topology game protocol. 

## purpose ##
 * reduce reliance on existing faf proxy
 * This stands to eliminate certain forms of desync 
 * reduce server bandwidth.  
 * possible reconnect/resume support after tcp disconnect?

## components ##

1. a localhost proxy that simulates the framing data of /n/ other players over udp to localhost.  demuxes tcp streams into udp data received from 2 below from the server into the engine's udp receive port
  1. should remove its inbound commands, or verify the ones sent are received.
1. on the server side, a zero-copy muxer that receives tcp streams without udp framing data is normally sent over udp, but everything else that matters.  unclear how similar this is to replay data.  
  1. sends the entire tick over tcp to the player's localhost proxy above, including the player's commands.  if all players receive the same stream (unclear if this is exactly what a replay looks like at this time...) the transmission of one outbound network buffer to n sockets is pretty cheap and scalable.
  1. optional deflate on stream
  1. should be single-process, single thread C or java select IO handling numerous concurrent matches and taking the replay-server role of FAF defined elsewhere
1. FAF client support 
 1. toggle use in FAF
 1. define or register server mux before launch and include in the lobby pre-game meta
 1. encapsulate lobby protocol also? adding and removing players before the match?  

