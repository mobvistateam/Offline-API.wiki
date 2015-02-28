The Status code is used to identify the server response, code of API is as following:     
<table>
<tbody>
<tr><td><em><b>Status</b></em></td><td><em><b>Describe</b></em></td><td><em><b>Detail</b></em></td>
<tr><td>1000</td><td>success</td><td>Request normal, successful return advertising messages</td>
<tr><td>1001</td><td>appid is incorrect</td><td>The appid parameter is not correct, which must be integer</td>
<tr><td>1002</td><td>apikey is incorrect</td><td>The apikey parameter validation does not pass, which must be corresponding to the appid parameter</td>
<tr><td>1003</td><td>apikey is not allow</td><td>apikey can be used to request this interface only after our approval.</td>
<tr><td>1004</td><td>success</td><td>agent ip is not allowed</td>
<tr><td>1005</td><td>success</td><td>The state of APP or WapSite which appid parameter corresponding to is abnormal, only app/wapsite in running or pending state can obtain advertisement</td>
<tr><td>1100</td><td>success</td><td>No ads in this area</td>
</tbody>
</table>