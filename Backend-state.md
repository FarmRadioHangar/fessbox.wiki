* mixer
```javascript
{
  channels: {
    [channel_id]: {
      type       : 'dongle' | 'sip' | 'iax', // not important for now
      level      : Number (0-100),
      direction  : null | 'incoming' | 'outgoing' | 'operator',
      label      : String,
      mode       : 'master' | 'ivr' | 'on_hold' | 'ring' | 'defunct' | 'free' | channel_id,
      muted      : false | true,
      timestamp  : Number,
      autoanswer : null | 'master' | 'ivr' | 'on_hold' | user_id,
      connection: { // only when type is dongle
                    "rssi": "16, -81 dBm",
                    "mode": "GSM/GPRS",
                    "submode": "EDGE",
                    "provider": "Airtel TZ"
      },
      contact    : {
        number   : String,
        name     : String,
        location : {},
        notes    : {}
      },
      recording  : false | true // standalone incoming audio
    }
  },
  master: {
    out: { // null if there is no line_out connected
      level     : Number (0-100),
      muted     : false | true
    },
    in: { // null if there is no line_in connected
      level     : Number (0-100),
      muted     : false | true
    },
    recording: false | true // should the conference be recorded
  }
}
```

```
·   ·   ·   ·   rssi: evt.rssi,
·   ·   ·   ·   mode: evt.mode,
·   ·   ·   ·   submode: evt.submode,
·   ·   ·   ·   provider: evt.providername

```
* users
```javascript
{
    [user_id]: {
      level  : Number (0-100),
      muted : false | true,
      recording : false | true, // private conversations
      whisper: String(channel_id)
    }
}

```
* inbox
```javascript
{
    [message_id]: {
        type: 'sms_in' | 'sms_out' | 'voice_mail' | 'recording' | 'internal',
        timestamp: Number,
        source: tel. number | contact info | user_id | master, 
        content: text | url,
        tags: [String],
        reply_to: message_id | null
    }
}
```
* server_time
```javascript
Number (timestamp)
```