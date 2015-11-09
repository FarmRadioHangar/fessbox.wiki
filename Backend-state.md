```javascript
{
  channels: {
    [channel_id]: {
      level      : Number (0-100),
      direction  : 'incoming' | 'outgoing',
      number     : String,
      mode       : 'master' | 'ivr' | 'on_hold' | 'ringing' | 'defunct' | 'free' | host_id,
      muted      : false | true,
      duration   : Number,
      autoanswer : false | true,
      contact    : {
        number   : String,
        name     : String,
        location : {},
        notes    : {}
      },
      recording  : true
    }
  },
  master: {
    level     : Number (0-100),
    on_air    : false | true,
    recording : false | true,
    delay     : Number
  },
  hosts: {
    [host_id]: {
      recording : false | true,
      mode      : 'master' | channel_id | 'free',
      conn      : 'reachable' | 'lagged' | 'unreachable'
      whisper   : channel_id | null
    }
  }
}
```