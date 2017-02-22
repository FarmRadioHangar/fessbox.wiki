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

* messageSend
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
* messageDelete
```javascript
{
    [message_id]: null
}
```
* messageFavoriteSet
```javascript
    [message_ids]
```
* messageFavoriteUnset
```javascript
    [message_ids]
```
* messageTagsAdd
```javascript
{
    message_ids: [message_ids],
    tags: [String]
}
```
* messageTagsRemove
```javascript
{
    message_ids: [message_ids],
    tags: [String]
}
```
* inboxFetch
```javascript
{
    filter: [String], // by tags
    after_id: message_id | null,
    before_id: message_id | null, 
    count: Number,
    from: timestamp | null,
    to: timestamp | null,
    bucket_ids: Array
}
```
* inboxFetchPage
```javascript
{
    filter: [String], // by tags (...AND)
    reference_id: message_id | null,
    page: "before" | "after", 
    count: Number,
    bucket_ids: [String] // (...OR)
}
```
* inboxFetchRange
```javascript
{
    filter: [String], // by tags (...AND)
    from: timestamp | null,
    to: timestamp | null,
    bucket_ids: [String] // (...OR)
}
```
