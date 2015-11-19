```javascript
{
  channels: {
    [channel_id]: {
      type       : 'dongle' | 'sip' | 'iax', // not important for now
      level      : Number (0-100),
      direction  : 'incoming' | 'outgoing',
      number     : String,
      mode       : 'master' | 'ivr' | 'on_hold' | 'ringing' | 'defunct' | 'free' | host_id,
      muted      : false | true,
      duration   : Number,
      autoanswer : null | 'master' | 'ivr' | 'on_hold' | host_id,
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
    muted     : false | true,
    recording : false | true,
    delay     : Number
  },
  hosts: {
    [host_id]: {
      recording : false | true,
      level_in  : Number (0-100),
      level_out : Number (0-100),
      muted_in  : false | true,
      muted_out : false | true,
      mode      : 'master' | channel_id | 'free',
      conn      : 'reachable' | 'lagged' | 'unreachable'
      whisper   : channel_id | null
    }
  }
}
```