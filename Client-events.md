Events sent from client on GUI action

## Mixer events

* channelMuted
```javascript
{
    [channel_id]: false | true
}
```
* channelMode
```javascript
{
    [channel_id]: 'master' | 'ivr' | 'on_hold' | 'free' | host_id
}
```
notes:
'free' means that host initiated channel hangup
* channelAutoAnswer
```javascript
{
    [channel_id]: 'master' | 'ivr' | 'on_hold' | host_id | null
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
* channelCallNumber
```javascript
{
    [channel_id]: {
        number: Number,
        mode: 'master' | 'ivr' | 'on_hold' | host_id
    }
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
* hostInputLevel
```javascript
{
    [host_id]: Number (1-100)
}
```
* hostOutputLevel
```javascript
{
    [host_id]: Number (1-100)
}
```
* hostRecording
```javascript
{
    [host_id]: false | true
}
```
* hostInputMuted
```javascript
{
    [host_id]: false | true
}
```
* hostOutputMuted
```javascript
{
    [host_id]: false | true
}
```
* hostMode
```javascript
{
    [host_id]: 'master' | channel_id | null
}
```
* hostWhisper
```javascript
{
    [host_id]: channel_id
}
```
note: host can whisper to a channel only if both are in 'master' mode

## Address-book events

## Message events

* messageSend
```javascript
{
    type: "sms",
    contact_id: String, // in case of sms, this is the mobile number
    content: String
}
```