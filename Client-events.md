Events sent from client on GUI action
## Diagnostic events
* ping
* noop

## Mixer events
* channelProperty
```javascript
{
    [channel_id]: {
        name: 'muted' | 'mode' | 'recording' | 'level' | 'autoanswer'
        value: value
    }
}
```
* channelMuted
```javascript
{
    [channel_id]: false | true
}
```
* channelMode
```javascript
{
    [channel_id]: 'master' | 'ivr' | 'on_hold' | 'free' | user_id
}
```
notes:
'free' means that host initiated channel hangup
* channelAutoAnswer
```javascript
{
    [channel_id]: 'master' | 'ivr' | 'on_hold' | user_id | null
}
```
* channelRecording
```javascript
{
    [channel_id]: false | true
}
```
* channelVolume
```javascript
{
    [channel_id]: Number (1-100)
}
```
* channelContactInfo
```javascript
{
    [channel_id]: {
        [property] : value
    }
}
```
* channelCallNumber (see callNumber)
```javascript
{
    [channel_id]: {
        number: Number,
        mode: 'master' | 'ivr' | 'on_hold' | host_id
    }
}
```
* masterProperty
```javascript
{
    name: 'muted' | 'on_air' | 'recording' | 'level' | 'delay'
    value: value
}
```
* masterMuted
```javascript
false | true
```
* masterVolume
```javascript
Number (1-100)
```
* masterRecording
```javascript
false | true
```
* masterOnAir
```javascript
false | true
```
* masterDelay
```javascript
Number
```
* userVolume
```javascript
{
    [user_id]: Number (1-100)
}
```
* userProperty
```javascript
{
    [user_id]: {
        name: 'muted' | 'level' | 'recording',
        value: value
    }
}
```
* userMuted
```javascript
{
    [user_id]: false | true
}
```
* userRecording
```javascript
{
    [user_id]: false | true
}
```
* userWhisper
```javascript
{
    [user_id]: channel_id
}
```
note: user can whisper to a channel only if both are in 'master' mode

* hostVolume
```javascript
    Number (1-100)
```
* hostMuted
```javascript
    false | true
```
* callNumber
```javascript
{
        number: Number,
        mode: 'master' | 'ivr' | 'on_hold' | user_id,
        channel_id: channel_id | null
}
```
note: if channel_id is null, the system chooses automatically how to originate the call

## Address-book events
* addrBookSuggestions
```javascript
String
```
## Message events

* currentBucketUpdate
```javascript
bucket_id
```

* messages:send
```javascript
{
    [temp_id]: { // temp_id is used for referencing potential errors while sending
        type: "sms_out",
        //contact_id: String, // in case of sms, this is the mobile number
        endpoint: String, // in case of sms, this is the mobile number
        content: String,
        channel_id: channel_id | null, // force sending via channel_id 
        reply_to: message_id | null
    }
}
```
* messages:delete
```javascript
{
    [message_id]: null
}
```
* messages:favorite
```javascript
    [message_ids]
```
* messages:unfavorite
```javascript
    [message_ids]
```
* messages:addTags
```javascript
{
    message_ids: [message_ids],
    tags: [String]
}
```
* message:removeTags
```javascript
{
    message_ids: [message_ids],
    tags: [String]
}
```
* messages:fetch
```javascript
{
    tags: [String], // filter by tags (...AND)
    from: timestamp | null,
    to: timestamp | null,
    bucket_ids: [String] // (...OR)
}
```

## Q&A events

```
* questions:delete
```javascript
{
    [message_id]: null
}
```
* questions:favorite
```javascript
    [message_ids]
```
* questions:unfavorite
```javascript
    [message_ids]
```
* questions:fetch
```javascript
{
    tags: [String], // filter by tags (...AND)
    from: timestamp | null,
    to: timestamp | null,
    ids: [String] // (...OR)
}
```

## Call History events

```
* calls:delete
```javascript
{
    [message_id]: null
}
```
* calls:favorite
```javascript
    [message_ids]
```
* calls:unfavorite
```javascript
    [message_ids]
```
* calls:fetch
```javascript
{
    tags: [String], // filter by tags (...AND)
    from: timestamp | null,
    to: timestamp | null,
    ids: [String] // (...OR)
}
```