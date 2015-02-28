<table>
<tbody>
<tr><td><em><b>Parameter</b></em></td><td><em><b>Type</b></em></td><td><em><b>Required?</b></em></td><td><em><b>Description</b></em></td><td><em><b>Example</b></em></td>
<tr><td>apikey</td><td>string</td><td>Yes</td><td><b>Mandatory.</b> Uniquely identifies the publisher, which is a 32-bit encryption string. apikey can be used to request interface only after our approval.</td><td>apikey=8b74bgdf992e13e1ef0f70d72a35c6d2</td>
<tr><td>appid</td><td>int</td><td>Yes</td><td><b>Mandatory.</b> Uniquely identifies which app/site is integrated. ID generated after publishers add an app or wapsite.</td><td>appid=123</td>
<tr><td>restype</td><td>string</td><td>No</td><td>The returned Text format, which is limited to the following values,<br>
<b>json:</b>json text format<br>
<b>xml:</b> xml text format<br>
<b>default:</b> json<br>
</td><td>restype=json</td>
</tbody>
</table>

> **IMPORTANT:** All our API parameters are case sensitive, and in lower case. The use of upper case characters in any of the parameters name will cause our ad-server to ignore that parameter completely

Sample of a request using these parameters:     
http://net.rayjump.com/agentapi/ad?appid=1&apikey=8a44b3df992e13e1ef0f70d72a35c6d2&restype=json
