### WIP
Describe event attributes and stuff  
```
{
dst:'client|everyone|party', -> *mandatory*
context:'auth|chat|game|system', -> *mandatory*
func:'', -> *mandatory*
arg:string|obj,
[usr:'',]
[partyId:'']
}
```
### dst - event destination. 
* client - event is sent to particular user and in this case `usr` is userName
* party - event is sent to all users in particular party and in this case `partyId ` is id of the party
* everyone - event is sent to everyone
 
### context - game component responsoble for handling the event
* auth - events to deal with authentication
* chat - events to deal with chat itself, and also players and parties changes
* game - events to deal with game events such as startGame, endGame, CellValues, showResults, etc
* system  - system messages in chat

### func - event function to actually name an event action
in classic web client it was used as a part of an event handler function name