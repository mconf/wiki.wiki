The Load Balancer (LB) implements [BigBlueButton's standard API](http://code.google.com/p/bigbluebutton/wiki/081API), so that any application that integrates with Mconf-Live/BigBlueButton can also be used with the Load Balancer. This includes [Mconf-Web](https://github.com/mconf/mconf-web/wiki) and the integrations listed in [BigBlueButton's website](http://www.bigbluebutton.org/open-source-integrations/).

However, the LB's API currently has some small differences from BigBlueButton's API and more could be added in the future. But it is extremely important that, even with these small differences, the existent 3rd-party applications should not need to be adapted to use the Mconf infrastructure.

This API is built on top of the API of the **latest Mconf-Live**, that is based on **BigBlueButton 0.81**. Therefore, it supports everything from this version of Mconf-Live, with the differences described below and with a few restrictions described in the end of this page. To see everything that is supported by this API, read also these links:

* Latest version of Mconf-Live: https://github.com/mconf/wiki/wiki/Mconf-Live-API-Changes
* Base version of BigBlueButton in use: http://code.google.com/p/bigbluebutton/wiki/081API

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

Example response:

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

Example response:

This response will be returned if any of the metadata keys in the table above are used in a `create` call. This is a failure response, so the `create` call will **not** be completed (i.e. the meeting will not be created).

```xml
<response>
   <returncode>FAILED</returncode>
   <messageKey>invalidParameters</messageKey>
   <message>The URL you supplied has parameters that are not accepted.</message>
</response>
```
### Create via POST

<font color=red>This is still in development (not yet deployed in the [Mconf Network](https://github.com/mconf/wiki/wiki/Mconf-Network))</font>

Works in the same way it is done in [BigBlueButton's API](http://code.google.com/p/bigbluebutton/wiki/081API#Preupload_Slides) (read this link for more details) and is used to pre-upload slides when a meeting is created.

To test it you can use the command line tool `curl`. First save the following content in a file named `post_data.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?> 
<modules> 
    <module name="presentation"> 
        <document url="http://www.samplepdf.com/sample.pdf" /> 
    </module> 
</modules> 
```
Then generate a link to a create call and run:

```bash
curl -i -X POST --data-binary @post_data.xml '<your create call link>' --header "Content-Type:application/xml" 
```
Then, when you join the target web conference you should see [this pdf](http://www.samplepdf.com/sample.pdf) as the startup presentation.

### Indicating a preferred server

<font color=red>This is still in development (not yet deployed in the [Mconf Network](https://github.com/mconf/wiki/wiki/Mconf-Network))</font>

Using `preferredServer=<server>` as an extra parameter in a create call, the caller is able to select a server in spite of the load balancing algorithm. If the entered server is invalid, does not correspond to a server in the load balancer, or corresponds to a server that is disabled, this parameter will be ignored and a server will be selected using the standard load balancing algorithm.

The identifier for a server is the server's IP or domain name. In the Mconf Network, these identifiers are the names shown [in the dashboard](http://lb.mconf.org/dashboard) (e.g. `rnp-bsb.mconf.org` and `mconf1.ufrgs.br`). Only a single server can be passed at a time.

Example call:

```text
http://yourserver.com/bigbluebutton/api/create?name=abc&meetingID=abc&record=false&preferredServer=143.10.10.198&checksum=345bc221f9e332702d77fdbac3862636c8aba239
```

## Get Servers

<font color=red>This is still in development (not yet deployed in the [Mconf Network](https://github.com/mconf/wiki/wiki/Mconf-Network))</font>

This is a custom API call available only on the Load Balancer.

Returns a list of servers available in the Load Balancer with information about their status, geographic position and address.

This call requires no parameters.

Resource URL:

```text
http://yourserver.com/bigbluebutton/api/getServers?checksum=[checksum] 
```

Example call:

```text
http://yourserver.com/bigbluebutton/api/getServers.json?checksum=146ad52c5c82b4d948b661eb87cf6c09bd2a73fa
```

Example response:

```xml
<response>
  <returncode>SUCCESS</returncode>
  <servers>
    <server> <!-- a server that is enabled -->
      <name>server1.org</name>
      <address>server1.org</address>
      <url>http://server1.org</url>
      <status>2</status>
      <disabledByLB>false</disabledByLB>
      <disabledByLBReason/>
      <geoloc>
        <address>server1.org</address>
        <ip>200.0.1.2</ip>
        <countryCode>BR</countryCode>
        <countryCode3>BRA</countryCode3>
        <countryName>Brazil</countryName>
        <city>Porto Alegre</city>
        <latitude>-30.033300399780273</latitude>
        <longitude>-51.20000076293945</longitude>
        <continentCode>SA</continentCode>
      </geoloc>
      <isDisabled>false</isDisabled>
    </server>
    <server> <!-- a server that is disabled -->
      <name>server2.org</name>
      <address>server2.org</address>
      <url>http://server2.org</url>
      <status>2</status>
      <disabledByLB>true</disabledByLB>
      <disabledByLBReason>
        The status of the service 'Mconf-Live Version' is not OK (current value: CRITICAL), The status of the service 'Processor Report' is critical or higher (current value: CRITICAL)
      </disabledByLBReason>
      <geoloc>
        <address>server2.org</address>
        <ip>81.0.1.2</ip>
        <countryCode>DE</countryCode>
        <countryCode3>DEU</countryCode3>
        <countryName>Germany</countryName>
        <city>Berlin</city>
        <latitude>50.033987987897</latitude>
        <longitude>13.20890898799</longitude>
        <continentCode>EU</continentCode>
      </geoloc>
      <isDisabled>true</isDisabled>
    </server>
  </servers>
<response>
```
Tags in the response:

|  parameter | type |  meaning  |
|:----------:|:---------:|:-----:|
| name | string | The string used to identify this server in the Load Balancer |
| address | string | The IP or domain of the server |
| url | string | The entire URL of the server, including protocol and port (if not a default port) |
| status | integer | The status of the server in the monitoring system. Can be: `0` undefined; `1` pending (a request is being made); `2` up (the server is up and running); `3` down (the server is down); `4` unreachable (the server is unreachable). These statuses are based on [the statuses of hosts on nagios](http://nagios.sourceforge.net/docs/3_0/hostchecks.html). |
| disabledByLB | boolean,string | `true` if the server is automatically disabled by the Load Balancer, or `false` otherwise. _<font color=red>TODO: Remove?</font>_ |
| disabledByLBReason | string | If `disabledByLB` is `true`, this tag will contain a string with all the causes that made the server be disabled. _<font color=red>TODO: Remove?</font>_ |
| geoloc | - | A tag with nested tags including information about the geographic location of the server. This location is acquired from [GeoIP](http://www.maxmind.com/en/geolocation_landing) using the server's address. *Any* of its nested tags can be empty. |
| isDisabled | boolean | `true` if the server is disabled (either by an administrator or automatically by the Load Balancer), or `false` otherwise. Notice that if `disabledByLB` is `true`, this will always be `true` as well, otherwise this can be either `true` (disabled by an admin) or `false` (the server is enabled). If you just need to know if the server is enabled or not and don't need to know the reasons, use this flag. |

Possible failures:

* Invalid checksum (returns the standard response as returned by BigBlueButton/Mconf-Live)
* Unauthorized access (read [this section](https://github.com/mconf/wiki/wiki/_preview#all-calls-authorization))


## All calls: authorization

<font color=red>This is still in development (not yet deployed in the [Mconf Network](https://github.com/mconf/wiki/wiki/Mconf-Network))</font>

What changed: The LB checks whether the 3rd-party application is allowed to perform the actions they are trying to perform in the API call. In a `create` call, for example, if the parameter `record` is set the LB would check if the 3rd-party application is actually allowed to record meetings or not. If it is, the call proceeds as normal. Otherwise the LB responds with an error message.

**All API calls** are subjected to this verification, so all of the responses could return one of the errors described below.

The new error responses are: 

| messageKey | message | When it happens? |
|:------:|:----------:|:----------:|
| `permissionDenied` | This application is not currently allowed to access this API. | General error for whenever the application has no access at all to the API. |
| `permissionDenied` | This application is not allowed to record meetings. | When a `create` call tries to record but the application is not allowed to. |
| `permissionDenied` | This application is not allowed to have any more concurrent meetings. | When a `create` call fails because the 3rd-party application already reached its limit in the number of concurrent meetings. |

Example response:

```xml
<response>
   <returncode>FAILED</returncode>
   <messageKey>permissionDenied</messageKey>
   <message>This application is not currently allowed to access this API.</message>
</response>
```


## Current limitations

Almost all of the features available in the latest API of BigBlueButton/Mconf-Live are supported by the LB. See below the list of things that are not yet implemented in the LB:

* The `getConfigXML` API call. This is new in BigBlueButton 0.81 and was not yet implemented in the load balancer. 
* The `setDefaultConfigXML` API call. This is new in BigBlueButton 0.81 and was not yet implemented in the load balancer. 

If you happen to try anything besides the items above that is available in the API of Mconf-Live/BigBlueButton and it's not working on the LB, please contact us.