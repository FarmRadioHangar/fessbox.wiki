* channelMuted
```javascript
{
    [channel_id]: false | true
}
```
* channelMode
```javascript
{
    [channel_id]: 'master' | 'ivr' | 'on_hold' | 'ringing' | 'defunct' | 'free' | host_id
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
* messageSend
```javascript
{
    type: "sms",
    contact: String,
    content: String
}
```