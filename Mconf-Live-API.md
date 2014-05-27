This API is built on top of the API of **BigBlueButton 0.81**, therefore it supports everything from this version of BigBlueButton.

The latest version of Mconf-Live implements a few changes in [BigBlueButton's standard API](http://code.google.com/p/bigbluebutton/wiki/API). These changes are described below.


## getMeetings

What changed: Parameters were added to the response.

Response:

| Change | Param Name | When Returned | Type | Description |
|:------:|:----------:|:-------------:|:----:|:------------|
| Added  | `participantCount` (within `<meeting>`) | Always | Number | Number of *participants* in a meeting. It's the same `participantCount` returned in `getMeetingInfo`. |
| Added | `listenerCount` (within `<meeting>`) | Always | Number | Number of participants *in the audio conference* of a meeting. It's the same `listenerCount` returned in `getMeetingInfo`. |
| Added | `videoCount` (within `<meeting>`) | Always | Number | Number of participants *sharing video* in a meeting. |
| Added | `voiceBridge` (within `<meeting>`) | Always | Number | The voice bridge configured when the meeting was created (param `voiceBridge`). |
| Added | `dialNumber` (within `<meeting>`) | Always | String | The dial number configured when the meeting was created (param `dialNumber`). |

Example Response:

```xml
<response>
   <returncode>SUCCESS</returncode>
   <meetings>
      <meeting>
         <meetingID>test01</meetingID>
         <meetingName>Test</meetingName>
         <createTime>1315254777880</createTime>
         <attendeePW>ap</attendeePW>
         <moderatorPW>mp</moderatorPW>
         <hasBeenForciblyEnded>false</hasBeenForciblyEnded>
         <running>true</running>
         <participantCount>3</participantCount> <!-- Added -->
         <listenerCount>3</listenerCount> <!-- Added -->
         <videoCount>2</videoCount> <!-- Added -->
         <voiceBridge>71468</voiceBridge> <!-- Added -->
         <dialNumber>613-555-1234</dialNumber> <!-- Added -->
      </meeting>
   </meetings>
</response>
```

## getMeetingInfo

What changed: Parameters were added to the response.

Response:

| Change | Param Name | When Returned | Type | Description |
|:------:|:----------:|:-------------:|:----:|:------------|
| Added | `internalMeetingID` | Always | String | The internal identifier of this meeting. Can be used to access a video stream directly from Red5, for example. |
| Added | `listenerCount` | Always | Number | Number of participants *in the audio conference* of a meeting. It's the same `listenerCount` returned in `getMeetings`. |
| Added | `isPresenter` (within `<attendee>`) | Always | Boolean | True if the attendee is the current presenter. There can only be one presenter at a time in a meeting. |
| Added | `hasVideoStream` (within `<attendee>`) | Always | Boolean | True if the attendee is sharing his webcam. |
| Added | `videoStreamName` (within `<attendee>`) | Always | String | The string that identifies the video stream of this attendee. Can be used to access the video stream directly from Red5, for example. |

Example Response:

```xml
<response>
   <returncode>SUCCESS</returncode>
   <meetingName>Test</meetingName>
   <meetingID>test01</meetingID>
   <internalMeetingID> <!-- Added -->
      183f0bf3a0982a127bdb8161e0c44eb696b3e75c-1337964901471
   </internalMeetingID>
   <createTime>1315254777880</createTime>
   <voiceBridge>70775</voiceBridge>
   <attendeePW>ap</attendeePW>
   <moderatorPW>mp</moderatorPW>
   <running>true</running>
   <recording>false</recording>
   <hasBeenForciblyEnded>false</hasBeenForciblyEnded>
   <startTime>1315254785069</startTime>
   <endTime>0</endTime>
   <participantCount>2</participantCount>
   <maxUsers>20</maxUsers>
   <moderatorCount>1</moderatorCount>
   <listenerCount>1</listenerCount> <!-- Added -->
   <attendees>
      <attendee>
         <userID>1</userID>
         <fullName>John Doe</fullName>
         <role>MODERATOR</role>
         <isPresenter>true</isPresenter> <!-- Added -->
         <hasVideoStream>true</hasVideoStream> <!-- Added -->
         <videoStreamName>320x2409-1337964970779</videoStreamName> <!-- Added -->
      </attendee>
      <attendee>
         <userID>9wvp7mz15zpa</userID>
         <fullName>Dexter Morgan</fullName>
         <role>VIEWER</role>
         <isPresenter>false</isPresenter> <!-- Added -->
         <hasVideoStream>false</hasVideoStream> <!-- Added -->
         <videoStreamName/> <!-- Added -->
      </attendee>
   </attendees>
   <metadata/>
   <messageKey/>
   <message/>
</response>
```

## join

What changed: Parameters were added to the API call.

Parameters:

| Change | Param Name | When Returned | Type | Description |
|:------:|:----------:|:-------------:|:----:|:------------|
| Added | `guest` | Optional | Boolean | If `guest` is "true" (case insensitive), the user will have to wait until the moderator (any moderator of the meeting) approves or rejects her participation. If omitted, the user won't be a guest (default behavior). The roles defined by password are not affected: a guest could be a moderator or a viewer - the role will take place after the meeting moderator approves her participation. |

Example Requests:

```bash
http://yourserver.com/bigbluebutton/api/join?meetingID=test01&password=mp&fullName=John&guest=true&checksum=1234
```

## getRecordings

What changed: Parameters were added to the API call.

Parameters:

| Change | Param Name | When Returned | Type | Description |
|:------:|:----------:|:-------------:|:----:|:------------|
| Added | `meta` | Optional | String | You can pass one or more metadata values to filter the recordings returned. The format of these parameters is the same as the metadata passed to the `create` call. For more information see [this page](https://code.google.com/p/bigbluebutton/wiki/API#Create_Meeting) |

Example Requests:

```bash
http://yourserver.com/bigbluebutton/api/getRecordings?meta_presenter=joe&meta_category=education&checksum=1234
```

## getStats

What changed: New API call that returns basic stats about the meetings held in the server. The stats are only generated for meetings that were created with record=true (see [this page](https://code.google.com/p/bigbluebutton/wiki/API#Create_Meeting)).

Parameters:

| Param Name | Required / Optional | Type | Description |
|:----------:|:-------------------:|:----:|:------------|
| `meetingID` | Optional | String | A meeting ID for get the stats. It can be a set of meetingIDs separate by commas. If the meeting ID is not specified, it will get ALL the stored stats. The semantics for this parameters is the same as in the getRecordings call (see [this page](https://code.google.com/p/bigbluebutton/wiki/API#getRecordings)).|

Example Requests:

```bash
http://yourserver.com/bigbluebutton/api/getStats?checksum=1234
http://yourserver.com/bigbluebutton/api/getStats?meetingID=Meeting1&checksum=1234
http://yourserver.com/bigbluebutton/api/getStats?meetingID=Meeting1,Meeting2,Meeting3&checksum=1234
```

Example Response:

```xml
<response>
  <returncode>SUCCESS</returncode>
  <stats>
    <meeting>
      <meetingID>test01</meetingID>
      <meetingName>Test</meetingName>
      <recordID>183f0bf3a0982a127bdb8161e0c44eb696b3e75c-1337964901471</recordID>
      <startTime>1401206434944</startTime>
      <endTime>1401206455564</endTime>
      <participants>
        <participant>
          <userID>josy6efffm6e</userID>
          <userName>John Doe</userName>
          <joinTime>1401206434944</joinTime>
          <leftTime>1401206455459</leftTime>
        </participant>
        <participant>
          <userID>9wvp7mz15zpa</userID>
          <userName>Dexter Morgan</userName>
          <joinTime>1401206434944</joinTime>
          <leftTime>1401206455459</leftTime>
        </participant>
      </participants>
    </meeting>
  </stats>
</response>
```