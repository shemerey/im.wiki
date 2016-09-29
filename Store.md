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

* [Team Object](#teamObject)
* channelObject
* messageObject

### teamObject