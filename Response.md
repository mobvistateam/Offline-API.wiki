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
<tr><td>impression_url</td><td>notify this URL when impression  happens</td><td>http://agentapi.rayjump.com/agent_impression.php?campagin_id=1&....</td>
<tr><td>trackurl</td><td>Ad click link, notice that this url is within an hour of effective</td><td>http://agentapi.rayjump.com/agentapi/click?cid=112&aid=33921</td>
<tr><td>campaign_id</td><td>Campaign ID</td><td>127</td>
<tr><td>trace_app_id</td><td>App ID</td><td>trace_app_id=com.tap4fun.spartanwar</td>
<tr><td>preview_url</td><td>Preview link</td><td>preview_url=https://play.google.com/store/apps/details?id=com.zplay.android.mm</td>
<tr><td>payout</td><td>Campaign payout</td><td>$0.30</td>
<tr><td>begintime</td><td>Beginning time stamp of ad validity period </td><td>1389628800</td>
<tr><td>endtime</td><td>Ending time stamp of ad validity period</td><td>1389628800</td>
<tr><td>icon_url</td><td>Url of ad icon</td><td>http://d11kdtiohse1a9.cloudfront.net/common/201403/399739_128X128.png</td>
<tr><td>allow_country</td><td>Allowed countries of campaigns</td><td>AF,AX,AL,AS,AD | ALL: means all country</td>
<tr><td>allow_device</td><td>Allowed devices of campaigns</td><td>android, ios</td>
<tr><td>cap</td><td>Total cap of the campaign</td><td>1000000</td>
<tr><td>video_urls</td><td>Video of campaigns</td>
<td>http://cdn-adn.rayjump.com/cdn-adn/16/08/31/18/42/57c6b49fed962.mp4</td>
<tr><td>ads_details</td><td>Image and text of campaigns</td><td>http://d11kdtiohse1a9.cloudfront.net/common/201403/201403281430377774_400X300.png</td>
<tr><td>title</td><td>App name</td><td>Wechat</td>
<tr><td>appdesc</td><td>App description</td><td>Free texting, voice messages, and video calls in your pocket</td>
<tr><td>appsize</td><td>App size</td><td>8.2</td>
<tr><td>startrate</td><td>App scores in Google Play</td><td>4.5</td>
<tr><td>category</td><td>App category</td><td>Application</td>
<tr><td>appinstall</td><td>Number of app installation in Google Play</td><td>500,000,000 – 1,000,000,000</td>
<tr><td>link_type</td><td>the link type of app</td><td>googleplay/apk/other</td>
<tr><td>new_cap</td><td>cap_timestamp</td><td>50_1481599167</td>
</tbody>
</table>

**Important:** Add device Information in the trackurl:    
  
When user click the trackurl, you need add {android device id} & {imei} & {google advertising id} with the real value of the user device, sub_id(sub channel id), and jump to the url.    
Example: http://agentapi.rayjump.com/agentapi/click?cid=112&aid=33921&did=24c939215bb67c43&im=354786062859323&gaid=38400000-8cf0-11bd-b23e-10b96e40000d&sub_id=1057&idfa=77B8659E-BF7C-44DC-9559-D425AAD23391 

> Note:     
1. What is [Google Advertising ID](https://support.google.com/googleplay/android-developer/answer/6048248?hl=en)?    
2. The conversion figure can not be matched if the androidId ,imei or idfa is wrong.


***

**JSON Response Example**    
```java
{"status":1000,"describe":"success","campaigns":{"campaign_133":{"campaign_id":"133","trace_app_id":"com.tap4fun.spartanwar","preview_url":"https:\/\/play.google.com\/store\/apps\/details?id=com.tap4fun.spartanwar","trackurl":"http:\/\/net.mobvista.com\/click?p=eyJja......lmIn0%3D","payout":".6","begintime":"1396022400","endtime":"1427644799","icon_url":"http:\/\/d11kdtiohse1a9.cloudfront.net\/common\/201403\/201403291044087458_128X128.png","title":"FarmVille-US","appdesc":"More addictive than Clash of Clans, Join now!","appsize":"48","startrate":"4.3","category":"Game","appinstall":"1000-2000","allow_country":"GB","allow_device":"android","cap":"1000000","video_urls":{"video_2004":"http://cdn-adn.rayjump.com/cdn-adn/16/08/31/18/42/57c6b49fed962.mp4","video_2007": "http://cdn-adn.rayjump.com/cdn-adn/16/08/31/57c6a41b4921d.mp4"},"ads_details":{"image_0":"http:\/\/d11kdtiohse1a9.cloudfront.net\/common\/201403\/201403291044459009_320X50.jpg"}}}}
```

**XML Response Example**    
```java
<response>    
<status>1000</status>    
<describe>success</describe>    
<campaigns>    
<campaign_150>    
<campaign_id>150</campaign_id>   
<trace_app_id>com.boyaa.androidmarkettaiyu</trace_app_id>    
<preview_url>    
https://play.google.com/store/apps/details?id=com.boyaa.androidmarkettaiyu    
</preview_url>    
<trackurl>    
http://agentapi.rayjump.com/agentapi/click?cid=112&aid=33921    
</trackurl>    
<payout>.8</payout>    
<begintime>1390233600</begintime>    
<endtime>1422719999</endtime>    
<icon_url>    
http://d11kdtiohse1a9.cloudfront.net/common/201401/201401211548317728_128X128.jpg    
</icon_url>    
<title>Texas Poker Th</title>    
<appdesc>app describtion</appdesc>    
<appsize>12</appsize>    
<startrate>4.1</startrate>    
<category>Game</category>    
<appinstall>1</appinstall>    
<allow_country>TH</allow_country>    
<allow_device>android</allow_device>    
<cap>1000000</cap>
<video_urls>    
<video_2004>http://cdn-adn.rayjump.com/cdn-adn/16/08/31/18/42/57c6b49fed962.mp4</video_2004>    
<video_2007>http://cdn-adn.rayjump.com/cdn-adn/16/08/31/57c6a41b4921d.mp4</video_2007>
</video_urls>  
<ads_details>    
<image_49>http://d11kdtiohse1a9.cloudfront.net/04021156272247_320X50.jpg</image_49>    
<image_50>http://d11kdtiohse1a9.cloudfront.net/04021156561312_320X480.jpg</image_50>    
<image_51>http://d11kdtiohse1a9.cloudfront.net/04021158468154_480X320.png</image_51>    
<image_52>http://d11kdtiohse1a9.cloudfront.net/04021200067834_400X300.png</image_52>    
</ads_details>     
</campaign_150>    
</campaigns>    
</response>    
```