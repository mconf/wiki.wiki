The Load Balancer (LB) implements [BigBlueButton's standard API](http://code.google.com/p/bigbluebutton/wiki/API), so that any application that integrates with Mconf-Live/BigBlueButton can also be used with the Load Balancer. This includes [Mconf-Web](https://github.com/mconf/mconf-web/wiki) and the integrations listed in [BigBlueButton's website](http://www.bigbluebutton.org/open-source-integrations/).

However, the LB's API currently has some small differences from BigBlueButton's API and more could be added in the future. But it is extremely important that, even with these small differences, the existent 3rd-party applications should not need to be adapted to use the Mconf infrastructure.

The differences between the API of the LB and the API of Mconf-Live/BigBlueButton are described below.

## Root path

What changed: Accessing the root path of the API will return information about the server. In the LB some information was added to the response to include details about itself.

Response:

| Change | Param Name | When Returned | Type | Description |
|:------:|:----------:|:-------------:|:----:|:-----------:|
| Added | `custom` | Always | Block | Only a tag to group other tags. |
| Added | `name` | Always | String | Name of the application. |
| Added | `version` | Always | String | Current version of the application. |
| Added | `deploy` | Always | Number | Current deploy number (incremental since the first deploy). |
| Added | `revision` | Always | String | Current git revision. |

Example Response:

```xml
<response>
   <returncode>SUCCESS</returncode>
   <version>0.8</version>
   <custom> <!-- Added -->
      <name>mconf-lb</name> <!-- Added -->
      <version>0.3.0</version> <!-- Added -->
      <deploy>16</deploy> <!-- Added -->
      <revision>66c201586e9eecf233108cfb69ff771de3b21d6a</revision> <!-- Added -->
   </custom>
</response>
```

## Create

What changed: Some metadata keys are used internally by the LB, so they **cannot** be used by the integrations. If a `create` call has one of the reserved metadata keys, the LB will respond with an error.

Restricted keys:

| Key | Description |
|:------:|:----------:|
| `mconflb-guid` | A globally unique identifier used to identify the load balancer |
| `mconflb-institution` | The institution (id) that created the meeting |
| `mconflb-institution-name` | The institution (name) that created the meeting |
| `mconflb-rec-server` | The recording server (id) where the recording will be stored |
| `mconflb-rec-server-url` | The recording server (url) where the recording will be stored |
| `mconflb-rec-server-key` | The recording server (public key) where the recording will be stored |

Example Response:

This response will be returned if any of the metadata keys in the table above are used in a `create` call. This is a failure response, so the `create` call will **not** be completed (i.e. the meeting will not be created).

```xml
<response>
   <returncode>FAILED</returncode>
   <messageKey>invalidParameters</messageKey>
   <message>The URL you supplied has parameters that are not accepted.</message>
</response>
```

## Servers

<font color=red>This is still in development (not yet deployed in the [Mconf Network](https://github.com/mconf/wiki/wiki/Mconf-Network))</font>

Example call:

http://yourserver.com/bigbluebutton/api/servers.json?timestamp=1381175025&checksum=146ad52c5c82b4d948b661eb87cf6c09bd2a73fa

Parameters:

| Key | Description |
|:------:|:----------:|
| `timestamp` |  |
| `checksum` |  |

Example success response:

XML
```xml
TBD
```
JSON
```js
TBD
```

Example failure response:

XML
```xml
TBD
```

JSON
```js
TBD
```

## All calls: authorization

<font color=red>This is still in development (not yet deployed in the [Mconf Network](https://github.com/mconf/wiki/wiki/Mconf-Network))</font>

What changed: The LB checks whether the 3rd-party application is allowed to perform the actions they are trying to perform in the API call. In a `create` call, for example, if the parameter `record` is set the LB would check if the 3rd-party application is actually allowed to record meetings or not. If it is, the call proceeds as normal. Otherwise the LB responds with an error message.

The new error responses are: 

| messageKey | message | When it happens? |
|:------:|:----------:|:----------:|
| `permissionDenied` | This application is not currently allowed to access this API. | General error for whenever the application has no access at all to the API. |
| `permissionDenied` | This application is not allowed to record meetings. | When a `create` call tries to record but the application is not allowed to. |
| `permissionDenied` | This application is not allowed to have any more concurrent meetings. | When a `create` call fails because the 3rd-party application already reached its limit in the number of concurrent meetings. |

Example Response:

```xml
<response>
   <returncode>FAILED</returncode>
   <messageKey>permissionDenied</messageKey>
   <message>This application is not currently allowed to access this API.</message>
</response>
```


## Current limitations

Not all of the features available in the API of BigBlueButton/Mconf-Live are available in the LB. See below the list of things that are not yet implemented in the LB:

* `create` calls via HTTP POST. This is used to pre-upload slides when creating a meeting. This means that the pre-upload of slides is not yet supported. For more information see [this page](https://code.google.com/p/bigbluebutton/wiki/API#Preupload_Slides). 