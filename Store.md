Here is main `Store` design document.

## Structure

We use redux in order to handle state of the app, our store has following structure.

```javascript
{
  currentTeam: teamObject,
  teams: [
     channelObject, 
     channelObject, 
     channelObject
  ],
  activeChannels: { 
       [teamObject.id]: channelObject, 
       [teamObject.id]: channelObject
  },
  channels: {
    [teamObject.id]: [
      channelObject, 
      channelObject, 
      channelObject
    ]
  },
  users: {
    [teamObject.id]: [
      userObject, 
      userObject, 
      userObject
    ]
  },
  messages: {
    [`${teamObject.id}#${channelObject.id}`]: [
      messageObject,
      messageObject,
      messageObject
    ]
  }
}
```

## First Level Objects

* [Team Object](#teamobject)
* [Channel Object](#channelobject)
* [User Object](#userobject)
* [Message Object](#messageobject)

### teamObject

This object represents entire `Team` we should keep it as simple and generic as possible. 

```js
{
  id: '123e456787feb05e1594', // required
  name: 'ReactJS', // required
  userId: userObject.id, // required
  status: 'new', // required ['new', 'online', 'offline']
  // --- Optional Fields ---
  icon: 'http://www.seaicons.com/wp-content/uploads/2015/10/chat-irc-icon.png',
}
```

### channelObject

This object represent each `Channel` within the team. It can be at least two types `personal` and `group`  

```js
{
    this.id = id || _.uniqueId()
    this.teamId = teamId
    this.name = name
    this.type = type
    this.topic = topic
    this.memberIds = memberIds || []
    this.isMember = isMember || false
    this.unreadCount = unreadCount || 0
    this.lastRead = lastRead || new Date()
}
```
### userObject

This object represents `User` in a team.

```js
{
  id: '123e456787feb05e1594', // required
  username: 'shemerey', // required
  status: 'online', // required ['online', 'offline', 'inactive', ...]
  // --- Optional Fields ---
  displayName: 'Anton Shemerey',
  avatar: 'http://www.seaicons.com/wp-content/uploads/2015/10/chat-irc-icon.png',
}
``` 

### messageObject

This object represents `Message`. 

```js
{
  id: '123e456787feb05e1594', // required

  // This is Sender object and it's required
  from: {
    teamId, // required
    channelId, // required
  },

  // This is Reciver object and it's required
  to: {
    teamId, // required
    channelId, // required
  }, 

  text: 'this is Reference site about Lorem Ipsum, giving information ...', // required
  created_at: new Date(), // required
  // --- Optional Fields ---
  state: 'new', // can be ['new', 'sent', 'recived', 'seen', 'edited', ...]
}
```
