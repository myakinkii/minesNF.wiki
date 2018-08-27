### WIP
Describe event attributes and stuff  
```
{
dst:'client|everyone|party',
context:'auth|chat|game|system',
func:'',
arg:string|obj,
[usr:'',]
[partyId:'']
}
```
dst - event destination. 
* client - event is sent to particular user and in this case `usr` is userName
* party - event is sent to all users in particular party and in this case `partyId ` is id of the party
* everyone - event is sent to everyone
 
  context - game component responsoble for handling