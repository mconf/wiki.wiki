The load balancer implements [BigBlueButton's standard API](http://code.google.com/p/bigbluebutton/wiki/API), so that any application that integrates with Mconf-Live/BigBlueButton, can also be used with the load balancer. This includes [Mconf-Web](https://github.com/mconf/mconf-web/wiki) and the integrations listed in [BigBlueButton's website](http://www.bigbluebutton.org/open-source-integrations/).

However, the Load Balancer's API currently has some very small differences from BigBlueButton's API and more could be added in the future. But it is extremely important that, even with these small differences, the existent front-end applications should not need to be adapted to use the Mconf infrastructure.

The differences from the API of Mconf-Live/BigBlueButton are described below.

## Root path

Accessing the root path of the API will return information about the server. In the load balancer some information was added to the response to include details about itself.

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