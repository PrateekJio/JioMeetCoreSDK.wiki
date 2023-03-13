# Core SDK Documentation
## SDK Implementation 

## Permissions
Adding Permissions - Since a video calling app needs camera/record-audio permissions you'll need this for the apps to work.

 Downloading,Camera, Recording Audio and Internet permissions are required. Add them to your manifest.
 ```
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.DOWNLOAD_WITHOUT_NOTIFICATION" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

# Adding aar file 
Please use https://github.com/JioMeet/JioMeet-SDK-AndroidNativeSDK.git to add aar file of jioMeet SDK on libs folder of your project.


# Initialisation 
we will be initialise the JMClient with the help of Android View Model  
 
## example 

```
class JMClientViewModel @Inject constructor(private val jmClient: JMClient()):ViewModel{

fun initJMClient(){
viewModelScope.launch {
jmClient.init()}}

```

## Join Meeting

First create JMJoinMeetingData type object. Following are the properties of this object.

|Property Name | Type |	Description |
| ------- | --- | --- |
| meetingId  |	String |	Meeting ID of the meeting user is going to join.|
| meetingPin |	String |	Meeting PIN of the meeting user is going to join.|
| displayName |	String |	Display Name with which user is going to join the meeting.|

```
 joinMeetingData = JMJoinMeetingData(
    meetingId: "8591303436",
    meetingPin: "KkMK1",
    displayName: "John wick")

viewModelScope.launch(){
jmClient.joinMeeting(joinMeetingData)
}
```


# Meeting Controls Methods
 Below All Methods will be called via SDK

Below All Methods will be called via SDK JMClient singleton instance.

## Get Local User
Summary

This method returns Local user object in a meeting.

Declaration
```
fun getMeetingLocalUser() -> JioParticipant 

```
Important

Please call this method only when local user has joined meeting successfully.

## Get Remote Users
Summary

This method returns all remote users objects in a meeting.

Declaration
```
fun getMeetingRemoteUsers() -> List<JioParticipant>
```
Important

Please call this method only when local user has joined meeting successfully.

## Get All Users
Summary

This method returns all users objects in a meeting.

Declaration
```
fun getMeetingUsers() -> List<JioParticipant>

```
Important

Please call this method only when local user has joined meeting successfully.


 Summary This method mute or unmute local user Audio.

# Declaration
```
  fun muteAudio(isMute: Boolean)
```
 Important  Please note if you are a normal user and host has done hard audio mute, you will not be able to unmute yourself. Please check whether room is hard muted or not before unmuting yourself.

### Parameters

Parameter Name	Type	Description
isMute	Boolean	Mute or Unmute Audio.
Example
```
jmClient.muteAudio(isMute: true)
```

## Mute/Unmute Local Video
### Summary This method mute or unmute local user Video.

Declaration

```
fun muteVideo(isMute: Boolean)
```
Parameters

Parameter Name	Type	Description
isMute	Boolean	Mute or Unmute Video.
Example
```
jmClient.muteVideo(isMute: false)
```
# SelfMute 
## self mute for local user in meeting 

### Declaration
```
fun muteSelfView(muteSelf: Boolean) 
```

## Example 
```
jmClient.muteSelfView(muteSelf:true)
```


# Raise Hand
##  Raise Local user hand in meeting.

### Declaration

```
fun raiseHand()
```
## Example

```
jmClient.raiseHand()
```
# Lower Hand
## Lower Local user hand in meeting.

### Declaration

```
fun lowerHand()
```
 ### Example

```
jmClient.lowerHand()
```

# Hard Mute/Unmute User's Audio
## This method do hard audio mute of all participants in meeting.

 Important This method should be called only by Host or Co-host. If any normal user try to perform this you will get error. Once a room is hard audio muted, only host and co-host will be able to unmute themselves.

### Declaration

```
suspend fun hardMuteUnMuteParticipantsAudio(isMute: Boolean)
```
Parameters

Parameter Name	Type	Description
isMute	Boolean	wheather hard mute is enabled or not.
 Example
```
viewModelScope.launch(){
jmClient.hardMuteUnMuteParticipantsAudio(isMute: true)
}
```
# Soft Mute Users Audio
## This method do soft audio mute of all participants in meeting.

Important This method should be called only by Host or Co-host. If any normal user try to perform this you will get error. Once a room is soft audio muted, all participants audio will be muted. Users can unmute themselves.

Declaration

suspend fun softMuteUnMuteParticipantsAudio()

### Usage Example

```
viewModelScope.launch(){
jmClient.softMuteUnMuteParticipantsAudio()
}
```

# Lowers All Users Hands
## This method lowers all raised hands in the meeting.

Important This method should be called only by Host or Co-host. If any normal user try to perform this you will get error.

### Declaration
```
suspend fun lowerAllParticipantsRaisedHands()
```
 Example
```
viewModelScope.launch(){
jmClient.lowerAllParticipantsRaisedHands()
}
```

# Observations and callback Meeting Events

The methods of JmClientEvent will be triggered by JioMeet SDK to notify updates happening in the meeting like user join/leave meeting, mic/video status updates of local and remote users, etc

using below method you can get the callback - events from JmClient  

```
viewModelScope.launch {   
 jmClient.observeJmClientEvent().collect {    
    when(it) {          
  is OnUserJoinMeeting -> {            }}  
  }}

```

# User Joined Meeting Successfully
 this event triggered when Local User Successfully joined a meeting.

```
OnUserJoinMeeting(val meetingId: Int,val isMuted: Boolean)

```
# User Remote user joined Meeting Successfully 
 this event trigger when remote User Successfully joined a meeting.
```
OnRemoteUserJoinMeeting(val meetingId: Int?,val user: String?)

```
# User Leave the meeting Succesfully
 this event triggered when User Successfully leave the meeting 

```
OnUserLeaveMeeting(val uid: String)

```



# User Left Meeting
 Triggered when a  Users leaves the meeting.

Declaration
```
 fun leaveMeeting(deviceId: String?)
```

| Argument Name | Type  | Description|
| ------- | --- | --- |
| data | JMJoinMeetingData | Meeting Data which include meeting id, pin and user display name. |


## JMNetworkQuality
Description

Network quality in meeting

Declaration
```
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





Value Name | Description
-- | --
goodExperience | Network quality is good and stable.
lowQuality | Network quality is not good. User will get low resolution video streams of remote users.
audioOnly | Network quality is very bad. User can unsubscribe all remote video streams and only subscibe remote audio streams until network got restored to good.
detecting | Network quality in unknown





