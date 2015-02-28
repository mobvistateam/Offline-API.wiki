Two returned text format: json and xml, developers can obtain the appropriate format based on the needs of their own programs, developers need to pass parameters restype, json is default format returned.
> Note:    
1)	The returned ad list contains ad validity.    
2)	The click url is only valid in a day, that is to say, clicks after the day you request will not be received.    
3)	The returned number of ads may change, because there may be some ads between two requests is manually stopped.    

Returned content includes following parameters:    
<table>
<tbody>
<tr><td><em><b>Field</b></em></td><td><em><b>Description</b></em></td><td><em><b>Example</b></em></td>
<tr><td>status</td><td>Status code</td><td>100</td>
<tr><td>describe</td><td>The description of the status</td><td>success</td>
<tr><td>img</td><td>Image url for src attribute</td><td>http://d11kdtiohse1a9.cloudfront.net/common/201404/201404011111296192_320X50.gif</td>
<tr><td>status</td><td>Status code</td><td>100</td>
<tr><td>status</td><td>Status code</td><td>100</td>
<tr><td>status</td><td>Status code</td><td>100</td>
<tr><td>status</td><td>Status code</td><td>100</td>
<tr><td>status</td><td>Status code</td><td>100</td>






</tbody>
</table>