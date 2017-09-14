* [Communications Hub](hub-packets)
 TO : {"register":["channel"]}
 FROM : {"nodeName":"7c216723-fe7e-41b8-912a-bdf259b8f053","source":"ChannelController","status":"registered"}

* [HeyuHelper](HeyuHelper)
 FROM : {"destination":"deviceEvent","data":{"source":"X10","action":"Off","house":"B","unit":"14","x10_Source":"SNDC"}
 TO : {"destination":"heyu",{"action":"Off", "house":"B", "unit":"14"}

* [DeviceMapper](DeviceMapper)
 TO : {"destination":"mapDevice, "data":{"source":"heyu","action":"Off","house":"C","unit":"3","x10_Source":"SNDC"}}
 FROM : {"source":"mapDevice","data":{"deviceID":"landing.motion","action":"Off"}

 TO : {"destination":"mapDevice, "data":{"deviceID":"landing.motion","action":"Off"}
 FROM : {"source":"mapDevice", "data":{"destination":"heyu","action":"Off","house":"C","unit":"3","x10_Source":"SNDC"}}

* [IPFMHelper](IPFMHelper)

* [Device mapper](deviceMapper)

* [Messenger](Messenger)

* 