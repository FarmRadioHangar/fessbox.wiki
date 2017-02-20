* channelUpdate
```javascript
{
    [channel_id]: {} // as defined in Backend state; if null - delete
}
```
* channelVolumeChange

```javascript
{
    [channel_id]: Number (0-100)
}
```
* masterUpdate
```javascript
{
    level     : Number (0-100),
    on_air    : false | true,
    muted     : false | true,
    recording : false | true,
    delay     : Number
}
```
* masterVolumeChange
```javascript
Number (1-100)
```
* hostUpdate
```javascript
// as defined in Backend state; if null - delete
{
    level     : Number (0-100),
    muted     : false | true,
}
```
* hostVolumeChange
```javascript
Number (1-100)
```
* userUpdate
```javascript
{
    [user_id]: {} // as defined in Backend state; if null - delete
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

* inboxUpdate

>Signals a change in the server message store

```javascript
{
    [message_id]: { // if object is null, delete the message_id
        type: 'sms_in' | 'sms_out' | 'voice_mail' | 'recording',
        timestamp: Number,
        tags: [String],
        // source: tel. number | contact info | user_id | master, // deprecated, use endpoint
        endpoint: tel. number | contact info | user_id | master,
        content: text | url,
        reply_to: message_id | null
    }
}
```

* inboxMessages

>Response to a client message fetch query

```
```

* messageSent
```javascript
temp_id
```