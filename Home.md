# Core SDK Documentation
## SDK Implementation 

### Adding aar file 
Please use shared aar file 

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
create  JMJoinMeetingConfig type object. Following are the properties of this object.
```kotlin
 jmJoinMeetingConfig = JMJoinMeetingConfig(
                userRole = userRole,
                isInitialAudioOn = true,
                isInitialVideoOn = true
            )

```


**Decalaration**
```kotlin
viewModelScope.launch(){
jmClient.joinMeeting(joinMeetingData,jmJoinMeetingConfig)
}
```

**Possible values for userRole are .speaker , .audience and .host(hostToken:
"Token") .**

**NOTE: Audience role are in which user can not send his audio and video stream, but he
can only consume remote users streams.**

**NOTE: Speaker role are in which user can send his audio and video stream and also
consume remote users streams.**

**NOTE: Host role is same as of speaker with extra capabilities of controlling meeting as
a host.**





### Meeting controls methods

Below All Methods will be called via SDK ```JMClient``` instance.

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


### Subscribe/Unsubscribe Remote User Audio
**Summary**

This method subscribe or unsubscribe a remote User's audio Stream

**Declaration**
```kotlin
fun subscribeRemoteUserAudio(id: String, isSubscribe: Boolean)
```

**Important**

When a remote user joins the meeting, by default you will not be able to hear his audio. You need to subscribe his audio by calling above method with isSubscribe value as true.

**Parameters**


Parameter Name | Type | Description
-- | -- | --
id | String | ID of remote user.
isSubscribe | Boolean | Wether to Subscribe Remote User's Audio or not.


### Subscribe/Unsubscribe Remote User Video
**Summary**

This method subscribe or unsubscribe a remote User's Video Stream

**Declaration**
```kotlin
fun subscribeRemoteUserVideo(id: String, isSubscribe: Boolean)
```

**Important**

When a remote user joins the meeting, by default you will not be able to observe his video stream. You need to subscribe his video stream by calling above method with isSubscribe value as true. This methos is helpful in scenarios when there are lot of users in meeting but you want to display video tiles of only few users. It will reduce app resource utilisation and network bandwidth also.

**Parameters**


Parameter Name | Type | Description
-- | -- | --
id | String | ID of remote user.
isSubscribe | Boolean | Wether to Subscribe Remote User's Video or not.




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

### Raise/Lower Hand

**Summary**

Raise or Lower Local user hand in meeting.

**Declaration**
```kotlin
fun raiseHand(isRaised: Bool)
```
**Usage Example**

```kotlin
jmClient.raiseHand(isRaise: true)
```
**Parameters**

| Parameter Name | Type  | Description  |
| ------- | --- | --- |
| isRaise | Bool | `true` to Raise Hand and `false` to lower hand. |


### Hard Mute/Unmute User's Audio
 This method do hard audio mute of all participants in meeting.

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
OnUserJoinMeeting(val meeting: JMMeeting, val user: JMMeetingUser)

```
### User Remote user joined Meeting Successfully 
 this event trigger when remote User Successfully joined a meeting.


**Declaration**

```kotlin
OnRemoteUserJoinMeeting(val meeting: JMMeeting,val user: JMMeetingUser)
```

### User Video Status get change succesfully

this event triggered when User Successfully change the video status of the meeting

**Declaration**
```kotlin
OnUserVideoStatusChanged(val meeting: JMMeeting, val user: JMMeetingUser,val isMuted:Boolean)

```

### User Audio Status get change successfully 

this event triggered when User Successfully change the audio status of the meeting 

**Declaration**
```kotlin 
OnUserAudioStateChanged(val meeting: JMMeeting,val user: JMMeetingUser, val isMuted:Boolean) 

```


### User Leave the meeting Succesfully
 this event triggered when User Successfully leave the meeting 

**Declaration**
```kotlin
OnUserLeaveMeeting(val id: String)

```

### User Left Meeting
 Triggered when a  Users leaves the meeting.

**Declaration**
```kotlin
 fun leaveMeeting()
```


## Sealed class, data class and Enums

Below is lists of all the definitions of Classes, sealed class, data class and the enums for Android

### JMJoinMeetingData

**Description**

Meeting Join Data

**Declaration**

```kotlin
data class JMJoinMeetingData(
    val meetingId: String,
    val meetingPin: String,
    val displayName: String
)
```

**Properties**

| Property Name | Type | Description |
| ------- | --- | --- |
| meetingId | String | Meeting ID of the meeting user is going to join. |
| meetingPin | String | Meeting PIN of the meeting user is going to join. |
| displayName | String | Display Name with which user is going to join the meeting. |



### JMUserRole

**Description**

User Role in meeting.

**Declaration**

```kotlin 
sealed interface JMUserRole
data class Host(val hostToken: String) : JMUserRole
object Speaker : JMUserRole
object Audience : JMUserRole

```

**Values**



Value Name | Description
-- | --
host(hostToken: String) | User role is Host. Please pass token in associated Value.
speaker | User Role is Speaker. User can send his Audio+Video Streams and also can see Remote Users Streams.
audience | User Role is Audience. User cannot send his Audio+Video Streams. He can only see Remote Users Streams.


### JMJoinMeetingConfig

**Description**

Meeting Join Configurations like user role, initial audio and video state, etc.

**Declaration**

```kotlin
data class JMJoinMeetingConfig(
    val userRole: JMUserRole,
    val isInitialAudioOn: Boolean,
    val isInitialVideoOn: Boolean,
    val canShareScreen: Boolean = false,
    val canShareWhiteBoard: Boolean = false
)
```

**Properties**

Property Name | Type | Description
-- | -- | --
userRole | JMUserRole | Role of the user in the meeting.
isInitialAudioOn | Bool | Initial Audio State of the user when user joins the meeting. If meeting is hard muted by a host, initial audio state will be muted and this setting will not take place.
isInitialVideoOn | Bool | Initial Video State of the user when user joins the meeting.


### JMMeetingJoinError

**Description**

Error while joining meeting.
**Declaration**

```kotlin

sealed interface JMMeetingJoinError

object InvalidConfigurationError:JMMeetingJoinError
object InvalidMeetingDetails:JMMeetingJoinError
object MeetingExpired:JMMeetingJoinError
object FailedToRegister:JMMeetingJoinError
data class FailedToJoinCall(val errorMessage: String) : JMMeetingJoinError
data class OtherError(val errorMessage:String):JMMeetingJoinError
```

**Values**



Value Name | Description
-- | --
invalidConfiguration | SDK got Error in getting configurations.
invalidMeetingDetails | Providing Meeting ID or Pin is invalid.
meetingExpired | Meeting has expired.
failedToRegisterUser | SDK Fails to register User for meeting due to some issue.
failedToJoinCall(errorMessage: String) | User fails to join call with some issue. Please check associated value for error message.
other(errorMessage: String) | Some Unknown issues occurred while joining meeting. Please check associated value for error message.

### JMMeeting

**Description**

Current Meeting Object

**Declaration**

```kotlin
data class JMMeeting(
    val meetingId: String,
    val participants: List<JMMeetingUser>,
    val localParticipant: List<JMMeetingUser>,
    val remoteParticipants: List<JMMeetingUser>,
    val isHardAudioMute: Boolean
)
```

**Properties**

Property | Type | Description
-- | -- | --
meetingID | String | Meeting ID.
participants | List<JMMeetingUser> | All Users in meeting (Local + Remote).
localParticipant | List<JMMeetingUser> | Local User Object.
remoteParticipants | List<JMMeetingUser> | Remote Users Objects.
isHardAudioMute | Boolean | Is Current Meeting Hard Audio Muted.


### JMMeetingUser

**Description**

Meeting User Object

**Declaration**
```kotlin
data class JMMeetingUser(val id: String, var userId: String, var displayName: String) {
    var id:String
    var displayName: String
    var userRole: JMMeetingUserRole
    var isSpeaker: Boolean = false
    var isAudioMuted: Boolean = false
    var isVideoMuted: Boolean = false
    var isHandRaised: Boolean = false
    var isLoudest: Boolean = false
    var isHardAudioMuted: Boolean = false
    var isSharingScreen: Boolean = false
}
```
**Properties**

Property | Type | Description
-- | -- | --
id | String | User id.
displayName | String | Display Name of the User.
userRole | JMMeetingUserRole | User's role in meeting. Possible values are .host, .speaker, .audience
isAudioMuted | Boolean | Is User's Audio Muted or Not.
isVideoMuted | Boolean | Is User's Video Muted or Not.
isHandRaised | Boolean | Is User's Hand Raised or Not..
isLoudest | Boolean | Is User's Volume is highest in meeting.
isHardAudioMuted | Boolean | Is User's Audio is Hard Muted.
isSharingScreen | Boolean | Is User is Sharing Screen.


### JMNetworkQuality

**Description**

Network quality in meeting

**Declaration**
```kotlin
enum class JMNetworkQuality {
    GOOD,
    BAD,
    POOR,
    DETECTING,
}
```

|Value Name | Description|
|-- | --|
|good | Network quality is good and stable.|
| bad | Network quality is not good. User will get low resolution video streams of remote users.|
| poor | Network quality is very bad. User can unsubscribe all remote video streams and only subscibe remote audio streams until network got restored to good.|
|detecting | Network quality in reading state|








