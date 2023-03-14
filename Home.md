# Core SDK Documentation
## SDK Implementation 

### Adding aar file 
Please use https://github.com/JioMeet/JioMeet-SDK-AndroidNativeSDK.git to add aar file of jioMeet SDK on libs folder of your project.

### Permissions
Adding Permissions - Since a video calling app needs camera/record-audio permissions you'll need this for the apps to work.

 Camera, Recording Audio and Internet permissions are required. Add them to your manifest.
 ```kotlin
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
 
 
```


### Initialisation 
we will be initialise the JMClient with the help of Android View Model  
 
**example** 
```kotlin
class JMClientViewModel @Inject constructor(private val jmClient: JMClient()):ViewModel{

fun initJMClient(){
viewModelScope.launch {
jmClient.init()}}

```

### Join Meeting

First create JMJoinMeetingData type object. Following are the properties of this object.

|Property Name | Type |	Description |
| ------- | --- | --- |
| meetingId  |	String |	Meeting ID of the meeting user is going to join.|
| meetingPin |	String |	Meeting PIN of the meeting user is going to join.|
| displayName |	String |	Display Name with which user is going to join the meeting.|

```kotlin
 joinMeetingData = JMJoinMeetingData(
    meetingId: "8591303436",
    meetingPin: "KkMK1",
    displayName: "John wick")

```

**Decalaration**
```kotlin
viewModelScope.launch(){
jmClient.joinMeeting(joinMeetingData)
}
```

### Meeting controls methods

Below All Methods will be called via SDK ```JMClient``` singleton instance.

### Get Local User
**Summary**

This method returns Local user object in a meeting.

**Declaration**
```kotlin
fun getMeetingLocalUser() -> JMMeetingUser 

```
**Important**

Please call this method only when local user has joined meeting successfully.

### Get Remote Users

**Summary**

This method returns all remote users objects in a meeting.

**Declaration**
```kotlin
fun getMeetingRemoteUsers() -> List<JMMeetingUser>
```
**Important**

Please call this method only when local user has joined meeting successfully.

### Get All Users
**Summary**

This method returns all users objects in a meeting.

**Declaration**

```kotlin
fun getMeetingUsers() -> List<JMMeetingUser>

```
**Important**

Please call this method only when local user has joined meeting successfully.


<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25; color: rgb(36, 41, 47); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Subscribe/Unsubscribe Remote User Audio</h3><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 47); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; font-weight: var(--base-text-weight-semibold, 600);">Summary</strong></p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 47); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This method subscribe or unsubscribe a remote User's audio Stream</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 47); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; font-weight: var(--base-text-weight-semibold, 600);">Declaration</strong></p><div class="highlight highlight-source-swift notranslate position-relative overflow-auto" style="box-sizing: border-box; position: relative !important; overflow: auto !important; margin-bottom: 16px; color: rgb(36, 41, 47); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin-top: 0px; margin-bottom: 0px; overflow-wrap: normal; padding: 16px; overflow: auto; line-height: 1.45; color: var(--color-fg-default); background-color: var(--color-canvas-subtle); border-radius: 6px; word-break: normal;"><span class="pl-k" style="box-sizing: border-box; color: var(--color-prettylights-syntax-keyword);">func</span> <span class="pl-en" style="box-sizing: border-box; color: var(--color-prettylights-syntax-entity);">subscribeRemoteUserAudio</span>(<span class="pl-smi" style="box-sizing: border-box; color: var(--color-prettylights-syntax-storage-modifier-import);"><span class="pl-en" style="box-sizing: border-box; color: var(--color-prettylights-syntax-entity);">uid</span></span>: <span class="pl-c1" style="box-sizing: border-box; color: var(--color-prettylights-syntax-constant);">String</span>, <span class="pl-smi" style="box-sizing: border-box; color: var(--color-prettylights-syntax-storage-modifier-import);"><span class="pl-en" style="box-sizing: border-box; color: var(--color-prettylights-syntax-entity);">isSubscribe</span></span>: <span class="pl-c1" style="box-sizing: border-box; color: var(--color-prettylights-syntax-constant);">Bool</span>)</pre></div><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 47); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; font-weight: var(--base-text-weight-semibold, 600);">Important</strong></p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 47); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">When a remote user joins the meeting, by default you will not be able to hear his audio. You need to subscribe his audio by calling above method with<span> </span><code style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: var(--color-neutral-muted); border-radius: 6px;">isSubscribe</code><span> </span>value as<span> </span><code style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: var(--color-neutral-muted); border-radius: 6px;">true</code>.</p><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 47); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; font-weight: var(--base-text-weight-semibold, 600);">Parameters</strong></p>

Parameter Name | Type | Description
-- | -- | --
uid | String | UID of remote user.
isSubscribe | Bool | Wether to Subscribe Remote User's Audio or not.






### Mute/Unmute Local Audio
 **Summary** 
 This method mute or unmute local user Audio.

**Declaration**

```kotlin
  fun muteAudio(isMute: Boolean)
```
 **Important**
  
**Please note** if you are a normal user and host has done hard audio mute, you will not be able to unmute yourself. Please check whether room is hard muted or not before unmuting yourself.

### Parameters

| Parameter Name | Type | Description |
| ------- | --- | --- |
| isMute | Boolean | Mute or Unmute Audio. |

**Example**

```kotlin
jmClient.muteAudio(isMute: true)
```

### Mute/Unmute Local Video
 **Summary**
 This method mute or unmute local user Video

**Declaration**

```kotlin
fun muteVideo(isMute: Boolean)
```
Parameters


| Parameter Name | Type | Description |
| ------- | --- | --- |
| isMute | Boolean | Mute or Unmute Video. |

**Example**
```kotlin
jmClient.muteVideo(isMute: false)
```


### Raise Hand
 **Raise Local user hand in meeting.**

**Declaration**

```kotlin
fun raiseHand()
```
**Example**

```kotlin
jmClient.raiseHand()
```
### Lower Hand

 Lower Local user hand in meeting.

**Declaration**

```kotlin
fun lowerHand()
```
 **Example**

```kotlin
jmClient.lowerHand()
```

### Hard Mute/Unmute User's Audio
 **This method do hard audio mute of all participants in meeting.**

 **Important** 

This method should be called only by Host or Co-host. If any normal user try to perform this you will get error. Once a room is hard audio muted, only host and co-host will be able to unmute themselves.

**Declaration**

```kotlin
 fun hardMuteUnMuteParticipantsAudio(isMute: Boolean)
```
**Parameters**

| Parameter Name | Type | Description |
| ------- | --- | --- |
| isMute | Boolean | wheather hard mute is enabled or not. |

 **Example**
```kotlin
viewModelScope.launch(){
jmClient.hardMuteUnMuteParticipantsAudio(isMute: true)
}
```
### Soft Mute Users Audio
 This method do soft audio mute of all participants in meeting.

***Important*** 
This method should be called only by Host or Co-host. If any normal user try to perform this you will get error. Once a room is soft audio muted, all participants audio will be muted. Users can unmute themselves.

**Declaration**
```kotlin
 fun softMuteUnMuteParticipantsAudio()
```
**Example**

```kotlin
viewModelScope.launch(){
jmClient.softMuteUnMuteParticipantsAudio()
}
```

### Lowers All Users Hands
 This method lowers all raised hands in the meeting.

**Important** 
This method should be called only by Host or Co-host. If any normal user try to perform this you will get error.

**Declaration**
```kotlin
fun lowerAllParticipantsRaisedHands()
```
 **Example**
```koltin
viewModelScope.launch(){
jmClient.lowerAllParticipantsRaisedHands()
}
```

## Observations and callback Meeting Events

The methods of JmClientEvent will be triggered by JioMeet SDK to notify updates happening in the meeting like user join/leave meeting, mic/video status updates of local and remote users, etc

**Important**

using below events you can get the callback - events from JmClient  

**example**

```kotlin
viewModelScope.launch {   
 jmClient.observeJmClientEvent().collect {    
    when(it) {          
  is OnUserJoinMeeting -> {            }}  
  }}

```

### User Joined Meeting Successfully
 this event triggered when Local User Successfully joined a meeting.

**Declaration**
```kotlin
OnUserJoinMeeting(val meetingId: Int,val isMuted: Boolean)

```
### User Remote user joined Meeting Successfully 
 this event trigger when remote User Successfully joined a meeting.


**Declaration**

```kotlin
OnRemoteUserJoinMeeting(val meetingId: Int?,val user: String?)
```

### User Video Status get change succesfully

this event triggered when User Successfully change the video status of the meeting

**Declaration**
```kotlin
OnUserVideoStatusChanged(val meetingId: Int,val user:String,val isMuted:Boolean)

```

### User Audio Status get change successfully 

this event triggered when User Successfully change the audio status of the meeting 

**Declaration**
```kotlin 
OnUserAudioStateChanged(val meetingId: Int,val user:String,val isMuted:Boolean) 

```


### User Leave the meeting Succesfully
 this event triggered when User Successfully leave the meeting 

**Declaration**
```kotlin
OnUserLeaveMeeting(val uid: String)

```

### User Left Meeting
 Triggered when a  Users leaves the meeting.

**Declaration**
```kotlin
 fun leaveMeeting()
```



### JMNetworkQuality

**Description**

Network quality in meeting

**Declaration**
```kotlin
public enum JMNetworkQuality : Int {
    case goodExperience
    case lowQuality
    case audioOnly
    case detecting
}
```

|Value Name | Description|
|-- | --|
|goodExperience | Network quality is good and stable.|
|lowQuality | Network quality is not good. User will get low resolution video streams of remote users.|
|audioOnly | Network quality is very bad. User can unsubscribe all remote video streams and only subscibe remote audio streams until network got restored to good.|
|detecting | Network quality in unknown|








