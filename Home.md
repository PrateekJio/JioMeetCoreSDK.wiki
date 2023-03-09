# Core SDK Documentation
## SDK Implementation 
Adding Dependencies - Dependencies for the Jiomeet Android SDK. 

```
dependency
{
    implementation(libs.androidx.activity.compose)
    implementation(libs.androidx.lifecycle.runtime)
    implementation(libs.androidx.lifecycle.runtime.compose)
    implementation(libs.androidx.lifecycle.viewmodel.ktx)
    implementation(libs.androidx.lifecycle.viewmodel.compose)
    implementation(libs.androidx.lifecycle.viewmodel.savedstate)
    implementation(libs.androidx.constraintlayout)
    implementation(libs.androidx.security.crypto)
    val composeBom = platform(libs.androidx.compose.bom)
    implementation(composeBom)
} 
```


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

# Downlaod important file 
## downloading .so files from server 


# Adding aar file 
Please use https://github.com/JioMeet/JioMeet-SDK-AndroidNativeSDK.git to add aar file of jioMeet SDK on libs folder of your project.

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
    displayName: "John wick"
)
```

#  Create Meeting Configuration
Create a JMJoinMeetingConfig type object. Following are the properties of this object.

Property Name	Type	Description
userRole JMUserRole	Role of the user in the meeting. Possible values are .host, .speaker, .audience. If you are assigning .host value, please pass the token in its argument.
isInitialAudioOn	Bool	Initial Audio State of the user when user joins the meeting. If meeting is hard muted by a host, initial audio state will be muted and this setting will not take place.
isInitialVideoOn	Bool	Initial Video State of the user when user joins the meeting.
```
 joinMeetingConfig = JMJoinMeetingConfig(
    userRole: .host(hostToken: "MD5hQxGAwjW2"),
    isInitialAudioOn: true,
    isInitialVideoOn: true
)
```
# Join Meeting with data and config
After creating JMJoinMeetingData and JMJoinMeetingConfig objects, call joinMeeting method of JMClient instance.

Following are the arguments of joinMeeting method.

Argument Name	Type	Description
data	JMJoinMeetingData	Meeting Data which include meeting id, pin and user display name.
config	JMJoinMeetingConfig	Meeting Configuration which include user role, mic and camera initial states.
client	JMClient?	A class conforming to JMClient protocol.

```
JMClient.instance.joinMeeting(
    data: joinMeetingData,
    config: joinMeetingConfig,
    role: self
)
```

# Meeting Controls Methods
### Below All Methods will be called via SDK

### Summary This method mute or unmute local user Audio.

## Declaration
```
fun muteLocalAudio(isMute: Boolean)
```
## Important  Please not if you are a normal user and host has done hard audio mute, you will not be able to unmute yourself. Please check wether room is hard muted or not before unmuting yourself.

### Parameters

Parameter Name	Type	Description
isMute	Boolean	Mute or Unmute Audio.
Example
```
JMClient.instance.muteAudio(isMute: true)
```

## Mute/Unmute Local Video
### Summary This method mute or unmute local user Video.

Declaration

fun muteLocalVideo(isMute: Boolean)
Parameters

Parameter Name	Type	Description
isMute	Boolean	Mute or Unmute Video.
Example
```
JMClient.instance.muteVideo(isMute: false)
```
# Raise Hand
##  Raise Local user hand in meeting.

### Declaration

```
fun raiseHand()
```
## Example

```
JMClient.instance.raiseHand()
```
# Lower Hand
## Lower Local user hand in meeting.

### Declaration

```
fun lowerHand()
```
 ### Example

```
JMClient.instance.lowerHand()
```

# Hard Mute/Unmute User's Audio
## This method do hard audio mute of all participants in meeting.

 Important This method should be called only by Host or Co-host. If any normal user try to perform this you will get error. Once a room is hard audio muted, only host and co-host will be able to unmute themselves.

### Declaration

```
fun hardMuteUnMuteParticipantsAudio(isMute: Boolean)
```
Parameters

Parameter Name	Type	Description
isMute	Boolean	wheather hard mute is enabled or not.
 Example
```
JMClient.instance.hardMuteUnMuteParticipantsAudio(isMute: true)
```
# Soft Mute Users Audio
## This method do soft audio mute of all participants in meeting.

Important This method should be called only by Host or Co-host. If any normal user try to perform this you will get error. Once a room is soft audio muted, all participants audio will be muted. Users can unmute themselves.

Declaration

fun softMuteUnMuteParticipantsAudio()
Usage Example
```
JMClient.instance.softMuteUnMuteParticipantsAudio()
```

# Lowers All Users Hands
## This method lowers all raised hands in the meeting.

Important This method should be called only by Host or Co-host. If any normal user try to perform this you will get error.

### Declaration
```
fun lowerAllParticipantsRaisedHands()
```
 Example
```
JMClient.instance.lowerAllParticipantsRaisedHands()
```

# User Left Meeting
## Triggered when a  Users leaves the meeting.

Declaration
```
 fun leaveMeeting(deviceId: String?)
```

| Argument Name | Type  | Description|
| ------- | --- | --- |
| data | JMJoinMeetingData | Meeting Data which include meeting id, pin and user display name. |


