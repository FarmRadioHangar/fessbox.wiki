```javascript
{
  channels: {
    [id]: {
      level      : Number (0-100),
      direction  : 'incoming' | 'outgoing',
      mode       : 'master' | 'ivr' | 'on_hold' | 'ringing' | 'defunct' | extension_number,
      muted      : false | true,
      contact    : {
        number   : String,
        name     : String,
        location : {},
        notes    : {}
      },
      recording  : true
    }
  },
  master: {},
  hosts: {}
}
```

socket.bind("initialize_mixer", function(data) { 
  console.log(data); /* {
       channels: {
               [id]: {
                       level: 80,
                       state: "defunct", "incoming", "outgoing", null,
                       endpoint: "master", "IVR", "on-hold", host extension, null,
                       mute: false,
                       solo: false,
                       contact: {},
                       recording: true,
               }
       },
       master: {
               level: 65,
               onair: true,
               recording: true,
               delay: 0
       },
       hosts: {
               101: {  
                       recording: true,
                       state: "registered", "master", channel, null,
                       whisper: // channel (when both host and channel are connected to master)
               }