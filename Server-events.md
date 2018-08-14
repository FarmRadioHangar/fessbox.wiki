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

* messages:update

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

* messages:list

>Response to a client message fetch query

```
```

* messages:sent
```javascript
temp_id
```

* questions:update

>Signals a change in the server questions store

```javascript
{
    [question_id]: { // if object is null, delete the question_id
        id: question_id,
        title: String,
        subscriber_phone: String,
        articles_count: Number,
        favorite: '1' | '0',
        state_id: Number,
        tags: [String],
        articles: [Object],
        closed_at: String
    }
}
```

* questions:list

>Response to a client message fetch query

```
```


* questions:update

>Signals a change in the server call history store

```javascript
{
    [call_id]: { // if object is null, delete the call_id
        filename: String,
        id: String,
        name: String,
        number: String,
        timestamp: String
    }
}
```