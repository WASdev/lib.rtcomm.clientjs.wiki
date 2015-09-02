<a name="module_rtcomm"></a>
## rtcomm

* [rtcomm](#module_rtcomm)
  * [.EndpointProvider](#module_rtcomm.EndpointProvider)
    * [.ready](#module_rtcomm.EndpointProvider+ready)
    * [.init(config, [onSuccess], [onFailure])](#module_rtcomm.EndpointProvider+init) ⇒ <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>
    * [.setRtcommEndpointConfig([config])](#module_rtcomm.EndpointProvider+setRtcommEndpointConfig)
    * [.getRtcommEndpoint([config])](#module_rtcomm.EndpointProvider+getRtcommEndpoint) ⇒ <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>
    * [.getMqttEndpoint()](#module_rtcomm.EndpointProvider+getMqttEndpoint) ⇒ <code>[MqttEndpoint](#module_rtcomm.MqttEndpoint)</code>
    * [.getPresenceMonitor()](#module_rtcomm.EndpointProvider+getPresenceMonitor) ⇒ <code>[PresenceMonitor](#module_rtcomm.PresenceMonitor)</code>
    * [.destroy()](#module_rtcomm.EndpointProvider+destroy)
    * [.setAppContext()](#module_rtcomm.EndpointProvider+setAppContext) ⇒ <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>
    * [.publishPresence(presenceConfig)](#module_rtcomm.EndpointProvider+publishPresence)
    * [.updateQueues()](#module_rtcomm.EndpointProvider+updateQueues)
    * [.joinQueue(queueid)](#module_rtcomm.EndpointProvider+joinQueue) ⇒ <code>boolean</code>
    * [.leaveQueue(queueid)](#module_rtcomm.EndpointProvider+leaveQueue)
    * [.leaveAllQueues()](#module_rtcomm.EndpointProvider+leaveAllQueues)
    * [.getAllQueues()](#module_rtcomm.EndpointProvider+getAllQueues) ⇒ <code>object</code>
    * [.getUserID()](#module_rtcomm.EndpointProvider+getUserID)
    * [.getEndpointConnection()](#module_rtcomm.EndpointProvider+getEndpointConnection)
    * [.setLogLevel(INFO,)](#module_rtcomm.EndpointProvider+setLogLevel)
    * [.getLogLevel()](#module_rtcomm.EndpointProvider+getLogLevel) ⇒ <code>string</code>
    * [.endpoints()](#module_rtcomm.EndpointProvider+endpoints) ⇒ <code>Array</code>
    * [.currentState()](#module_rtcomm.EndpointProvider+currentState)
    * ["newendpoint"](#module_rtcomm.EndpointProvider+event_newendpoint)
    * ["queueupdate"](#module_rtcomm.EndpointProvider+event_queueupdate)
    * ["presence_updated"](#module_rtcomm.EndpointProvider+event_presence_updated)
    * ["reset"](#module_rtcomm.EndpointProvider+event_reset)
  * [.MqttEndpoint](#module_rtcomm.MqttEndpoint) ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
    * [new MqttEndpoint()](#new_module_rtcomm.MqttEndpoint_new)
    * [.subscribe(topic)](#module_rtcomm.MqttEndpoint+subscribe)
    * [.unsubscribe(topic)](#module_rtcomm.MqttEndpoint+unsubscribe)
    * [.publish(topic, message)](#module_rtcomm.MqttEndpoint+publish)
    * [.destroy()](#module_rtcomm.MqttEndpoint+destroy)
  * [.PresenceMonitor](#module_rtcomm.PresenceMonitor) ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
    * [new PresenceMonitor()](#new_module_rtcomm.PresenceMonitor_new)
    * _instance_
      * [.add(topic)](#module_rtcomm.PresenceMonitor+add)
      * [.remove(topic)](#module_rtcomm.PresenceMonitor+remove)
      * [.getPresenceData()](#module_rtcomm.PresenceMonitor+getPresenceData) ⇒ <code>[array.&lt;PresenceNode&gt;](#module_rtcomm.PresenceMonitor.PresenceNode)</code>
      * [.getRootNode(topic)](#module_rtcomm.PresenceMonitor+getRootNode) ⇒ <code>PresenceNode</code>
      * [.destroy()](#module_rtcomm.PresenceMonitor+destroy)
      * ["updated"](#module_rtcomm.PresenceMonitor+event_updated)
    * _static_
      * [.PresenceNode](#module_rtcomm.PresenceMonitor.PresenceNode)
        * [.objName](#module_rtcomm.PresenceMonitor.PresenceNode+objName)
        * [.name](#module_rtcomm.PresenceMonitor.PresenceNode+name)
        * [.record](#module_rtcomm.PresenceMonitor.PresenceNode+record)
        * [.addressTopic](#module_rtcomm.PresenceMonitor.PresenceNode+addressTopic)
        * [.presenceTopic](#module_rtcomm.PresenceMonitor.PresenceNode+presenceTopic)
        * [.nodes](#module_rtcomm.PresenceMonitor.PresenceNode+nodes)
        * [.id](#module_rtcomm.PresenceMonitor.PresenceNode+id)
  * [.RtcommEndpoint](#module_rtcomm.RtcommEndpoint) ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
    * [new RtcommEndpoint()](#new_module_rtcomm.RtcommEndpoint_new)
    * _instance_
      * [.webrtc](#module_rtcomm.RtcommEndpoint+webrtc) : <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>
      * [.chat](#module_rtcomm.RtcommEndpoint+chat) : <code>[Chat](#module_rtcomm.RtcommEndpoint.Chat)</code>
      * [.available()](#module_rtcomm.RtcommEndpoint+available) ⇒ <code>boolean</code>
      * [.connect(endpoint)](#module_rtcomm.RtcommEndpoint+connect)
      * [.disconnect()](#module_rtcomm.RtcommEndpoint+disconnect)
      * [.accept(callback)](#module_rtcomm.RtcommEndpoint+accept) ⇒ <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>
      * [.reject()](#module_rtcomm.RtcommEndpoint+reject)
      * [.getUserID()](#module_rtcomm.RtcommEndpoint+getUserID) ⇒ <code>string</code>
      * [.ready()](#module_rtcomm.RtcommEndpoint+ready) ⇒ <code>boolean</code>
      * [.sessionStarted()](#module_rtcomm.RtcommEndpoint+sessionStarted) ⇒ <code>boolean</code>
      * [.sessionStopped()](#module_rtcomm.RtcommEndpoint+sessionStopped) ⇒ <code>boolean</code>
      * [.getRemoteEndpointID()](#module_rtcomm.RtcommEndpoint+getRemoteEndpointID) ⇒ <code>string</code>
      * [.getLocalEndpointID()](#module_rtcomm.RtcommEndpoint+getLocalEndpointID) ⇒ <code>string</code>
      * [.destroy()](#module_rtcomm.RtcommEndpoint+destroy)
      * ["session:started"](#module_rtcomm.RtcommEndpoint+session_started)
      * ["session:refer"](#module_rtcomm.RtcommEndpoint+session_refer)
      * ["session:ringing"](#module_rtcomm.RtcommEndpoint+session_ringing)
      * ["session:queued"](#module_rtcomm.RtcommEndpoint+session_queued)
      * ["session:ringing"](#module_rtcomm.RtcommEndpoint+session_ringing)
      * ["session:alerting"](#module_rtcomm.RtcommEndpoint+session_alerting)
      * ["session:failed"](#module_rtcomm.RtcommEndpoint+session_failed)
      * ["session:stopped"](#module_rtcomm.RtcommEndpoint+session_stopped)
      * ["webrtc:connected"](#module_rtcomm.RtcommEndpoint+webrtc_connected)
      * ["webrtc:disconnected"](#module_rtcomm.RtcommEndpoint+webrtc_disconnected)
      * ["webrtc:remotemuted"](#module_rtcomm.RtcommEndpoint+webrtc_remotemuted)
      * ["webrtc:failed"](#module_rtcomm.RtcommEndpoint+webrtc_failed)
      * ["chat:message"](#module_rtcomm.RtcommEndpoint+chat_message)
      * ["chat:connected"](#module_rtcomm.RtcommEndpoint+chat_connected)
      * ["chat:disconnected"](#module_rtcomm.RtcommEndpoint+chat_disconnected)
      * ["destroyed"](#module_rtcomm.RtcommEndpoint+event_destroyed)
      * ["onetimemessage"](#module_rtcomm.RtcommEndpoint+event_onetimemessage)
    * _static_
      * [.Chat](#module_rtcomm.RtcommEndpoint.Chat) ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
        * [new Chat()](#new_module_rtcomm.RtcommEndpoint.Chat_new)
        * [.enable(message)](#module_rtcomm.RtcommEndpoint.Chat+enable)
        * [.accept()](#module_rtcomm.RtcommEndpoint.Chat+accept)
        * [.reject()](#module_rtcomm.RtcommEndpoint.Chat+reject)
        * [.disable()](#module_rtcomm.RtcommEndpoint.Chat+disable)
        * [.send(message)](#module_rtcomm.RtcommEndpoint.Chat+send)
      * [.PhoneRTCConnection](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection) ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
        * [new PhoneRTCConnection()](#new_module_rtcomm.RtcommEndpoint.PhoneRTCConnection_new)
        * [.enable([config])](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+enable)
        * [.disable()](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+disable)
        * [.enabled()](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+enabled) ⇒ <code>boolean</code>
        * [.accept()](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+accept)
        * [.reject()](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+reject)
        * [.getState()](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+getState)
        * [.setBroadcast(broadcast)](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setBroadcast)
        * [.setMediaIn(value)](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setMediaIn)
        * [.setMediaOut(value)](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setMediaOut)
        * [.setLocalMedia([config], [callback])](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setLocalMedia)
      * [.WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection) ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
        * [new WebRTCConnection()](#new_module_rtcomm.RtcommEndpoint.WebRTCConnection_new)
        * _instance_
          * [.disable()](#module_rtcomm.RtcommEndpoint.WebRTCConnection+disable)
          * [.enabled()](#module_rtcomm.RtcommEndpoint.WebRTCConnection+enabled) ⇒ <code>boolean</code>
          * [.accept(callback)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+accept)
          * [.reject()](#module_rtcomm.RtcommEndpoint.WebRTCConnection+reject)
          * [.getState()](#module_rtcomm.RtcommEndpoint.WebRTCConnection+getState)
          * [.setBroadcast(broadcast)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+setBroadcast)
          * [.mute([audio or video])](#module_rtcomm.RtcommEndpoint.WebRTCConnection+mute)
          * [.unmute([audio or video])](#module_rtcomm.RtcommEndpoint.WebRTCConnection+unmute)
          * [.setMediaIn(value)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+setMediaIn)
          * [.setMediaOut(value)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+setMediaOut)
          * [.setLocalMedia([config], callback)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+setLocalMedia)
          * [.enableLocalAV(options, callback)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+enableLocalAV)
        * _inner_
          * [~webrtcConfig](#module_rtcomm.RtcommEndpoint.WebRTCConnection..webrtcConfig) : <code>object</code>
          * [~callback](#module_rtcomm.RtcommEndpoint.WebRTCConnection..callback) : <code>function</code>
    * _inner_
      * [~config](#module_rtcomm.RtcommEndpoint..config) : <code>object</code>
      * [~Event](#module_rtcomm.RtcommEndpoint..Event) : <code>Object</code>

<a name="module_rtcomm.EndpointProvider"></a>
### rtcomm.EndpointProvider
Provides Services to register a user and create Endpoints (RtcommEndpoints & MqttEndpoints)
<p>
This programming interface lets a JavaScript client application use 
a [Real Time Communication Endpoint](#module_rtcomm.RtcommEndpoint)
to implement WebRTC simply. When [instantiated](#module_rtcomm.EndpointProvider) 
& [initialized](#module_rtcomm.EndpointProvider+init) the
EndpointProvider connects to the defined MQTT Server and subscribes to a unique topic
that is used to receive inbound communication.
<p>
See the example in [EndpointProvider.init()](#module_rtcomm.EndpointProvider+init)
<p>

**Kind**: static class of <code>[rtcomm](#module_rtcomm)</code>  

* [.EndpointProvider](#module_rtcomm.EndpointProvider)
  * [.ready](#module_rtcomm.EndpointProvider+ready)
  * [.init(config, [onSuccess], [onFailure])](#module_rtcomm.EndpointProvider+init) ⇒ <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>
  * [.setRtcommEndpointConfig([config])](#module_rtcomm.EndpointProvider+setRtcommEndpointConfig)
  * [.getRtcommEndpoint([config])](#module_rtcomm.EndpointProvider+getRtcommEndpoint) ⇒ <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>
  * [.getMqttEndpoint()](#module_rtcomm.EndpointProvider+getMqttEndpoint) ⇒ <code>[MqttEndpoint](#module_rtcomm.MqttEndpoint)</code>
  * [.getPresenceMonitor()](#module_rtcomm.EndpointProvider+getPresenceMonitor) ⇒ <code>[PresenceMonitor](#module_rtcomm.PresenceMonitor)</code>
  * [.destroy()](#module_rtcomm.EndpointProvider+destroy)
  * [.setAppContext()](#module_rtcomm.EndpointProvider+setAppContext) ⇒ <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>
  * [.publishPresence(presenceConfig)](#module_rtcomm.EndpointProvider+publishPresence)
  * [.updateQueues()](#module_rtcomm.EndpointProvider+updateQueues)
  * [.joinQueue(queueid)](#module_rtcomm.EndpointProvider+joinQueue) ⇒ <code>boolean</code>
  * [.leaveQueue(queueid)](#module_rtcomm.EndpointProvider+leaveQueue)
  * [.leaveAllQueues()](#module_rtcomm.EndpointProvider+leaveAllQueues)
  * [.getAllQueues()](#module_rtcomm.EndpointProvider+getAllQueues) ⇒ <code>object</code>
  * [.getUserID()](#module_rtcomm.EndpointProvider+getUserID)
  * [.getEndpointConnection()](#module_rtcomm.EndpointProvider+getEndpointConnection)
  * [.setLogLevel(INFO,)](#module_rtcomm.EndpointProvider+setLogLevel)
  * [.getLogLevel()](#module_rtcomm.EndpointProvider+getLogLevel) ⇒ <code>string</code>
  * [.endpoints()](#module_rtcomm.EndpointProvider+endpoints) ⇒ <code>Array</code>
  * [.currentState()](#module_rtcomm.EndpointProvider+currentState)
  * ["newendpoint"](#module_rtcomm.EndpointProvider+event_newendpoint)
  * ["queueupdate"](#module_rtcomm.EndpointProvider+event_queueupdate)
  * ["presence_updated"](#module_rtcomm.EndpointProvider+event_presence_updated)
  * ["reset"](#module_rtcomm.EndpointProvider+event_reset)

<a name="module_rtcomm.EndpointProvider+ready"></a>
#### endpointProvider.ready
State of the EndpointProvider

**Kind**: instance property of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
<a name="module_rtcomm.EndpointProvider+init"></a>
#### endpointProvider.init(config, [onSuccess], [onFailure]) ⇒ <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>
init method

 This method is required to be called prior to doing anything else.  If init() is called w/ a userid, the
 userid is *automatically* registered.  If it is called w/out a userid, then the EndpointProvider is 
 *anonymous*.  A userid will be generated for security purposes called 'GUEST-<randomnumber>'.  This is 
 necessary to have a localEndpointID that can be used for MQTT security.

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| config | <code>Object</code> |  |  |
| config.server | <code>string</code> |  | MQTT Server |
| [config.userid] | <code>string</code> |  | User ID or Identity |
| [config.appContext] | <code>string</code> | <code>&quot;rtcomm&quot;</code> | App Context for EndpointProvider |
| [config.port] | <code>string</code> | <code>1883</code> | MQTT Server Port.  Defaults to 8883 if served over https |
| [config.useSSL] | <code>boolean</code> | <code>false</code> | use SSL for the MQTT connection. Defaults to true if served over https. |
| [config.managementTopicName] | <code>string</code> | <code>&quot;management&quot;</code> | managementTopicName on rtcomm server |
| [config.rtcommTopicPath] | <code>string</code> | <code>&quot;/rtcomm/&quot;</code> | MQTT Path to prefix managementTopicName with and register under |
| [config.createEndpoint] | <code>boolean</code> | <code>false</code> | Automatically create a [RtcommEndpoint](#module_rtcomm.RtcommEndpoint) |
| [config.monitorPresence] | <code>boolean</code> | <code>false</code> | Automatically create a presence monitor and emit events on the endpoint provider. |
| [onSuccess] | <code>function</code> |  | Callback function when init is complete successfully. |
| [onFailure] | <code>function</code> |  | Callback funtion if a failure occurs during init |

**Example**  
```js
var endpointProvider = new ibm.rtcomm.RtcommEndpointProvider();
var endpointProviderConfig = {
  server : 'messagesight.demos.ibm.com',
  userid : 'ibmAgent1@mysurance.org',
  rtcommTopicPath : '/rtcomm/',
  port : 1883,
  createEndpoint : true,
  credentials : null
};

// Initialize the Service. [Using onSuccess/onFailure callbacks]
// This initializes the MQTT layer and enables inbound Communication.
var rtcommEndpoint = null;
endpointProvider.init(endpointProviderConfig,
   function(object) { //onSuccess
       console.log('init was successful, rtcommEndpoint: ', object);
       rtcommEndpoint = object;
   },
   function(error) { //onFailure
      console.error('init failed: ', error);
     }
);
```
<a name="module_rtcomm.EndpointProvider+setRtcommEndpointConfig"></a>
#### endpointProvider.setRtcommEndpointConfig([config])
Pre-define RtcommEndpoint configuration.  This provides the means to create a common
configuration all RtcommEndpoints will use, including the same event handlers.  

*NOTE* This should be set PRIOR to calling getRtcommEndpoint()

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [config] | <code>[config](#module_rtcomm.RtcommEndpoint..config)</code> | Any of the parameters in this object can be passed. |
| [config.event] | <code>function</code> | Events are defined in [RtcommEndpoint](#module_rtcomm.RtcommEndpoint) |

**Example**  
```js
endpointProvider.setRtcommEndpointConfig({
  appContext : "testApp",
  ringtone: "resources/ringtone.wav",
  ringbacktone: "resources/ringbacktone.wav",
  chat: true,
  chatConfig: {},
  webrtc:true,
  webrtcConfig:{
    broadcast: { audio: true, video: true},
    iceServers: ["stun:stun1.l.google.com:19302", "stun:stun2.l.google.com:19302"],
  },
  'session:started': function(event) {

  }, 
  'session:alerting': function(event) {

  }
  });
```
<a name="module_rtcomm.EndpointProvider+getRtcommEndpoint"></a>
#### endpointProvider.getRtcommEndpoint([config]) ⇒ <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>
Factory method that returns a RtcommEndpoint object to be used by a UI component.
 <p>
 The RtcommEndpoint object provides an interface for the UI Developer to attach 
 Video and Audio input/output. Essentially mapping a broadcast stream(a MediaStream 
 that is intended to be sent) to a RTCPeerConnection output stream.   When an inbound 
 stream is added to a RTCPeerConnection, then the RtcommEndpoint object also informs the
 RTCPeerConnection where to send that stream in the User Interface.
 </p>

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
**Returns**: <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code> - RtcommEndpoint  
**Throws**:

- Error


| Param | Type | Description |
| --- | --- | --- |
| [config] | <code>[config](#module_rtcomm.RtcommEndpoint..config)</code> | Any of the parameters in this object can be passed. |

**Example**  
```js
var endpointProvider = new rtcomm.EndpointProvider();
 var endpointConfig = {
   chat: true,
   webrtc: true,
   };
 endpointProvider.getRtcommEndpoint(endpointConfig);
```
<a name="module_rtcomm.EndpointProvider+getMqttEndpoint"></a>
#### endpointProvider.getMqttEndpoint() ⇒ <code>[MqttEndpoint](#module_rtcomm.MqttEndpoint)</code>
Create Mqtt Endpoint

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
<a name="module_rtcomm.EndpointProvider+getPresenceMonitor"></a>
#### endpointProvider.getPresenceMonitor() ⇒ <code>[PresenceMonitor](#module_rtcomm.PresenceMonitor)</code>
Get the PresenceMonitor Object 

This object is used to add topics to monitor for presence.

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
<a name="module_rtcomm.EndpointProvider+destroy"></a>
#### endpointProvider.destroy()
Destroy all endpoints and cleanup the endpointProvider.

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
<a name="module_rtcomm.EndpointProvider+setAppContext"></a>
#### endpointProvider.setAppContext() ⇒ <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>
Set the AppContext. 

It is necessary to call setAppContext() prior to getRtcommEndpoint() if
init() has not been called

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
**Returns**: <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code> - EndpointProvider object  
**Throws**:

- <code>Error</code> Cannot change appContext once init'd

<a name="module_rtcomm.EndpointProvider+publishPresence"></a>
#### endpointProvider.publishPresence(presenceConfig)
Make your presence available

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  

| Param | Type | Description |
| --- | --- | --- |
| presenceConfig | <code>object</code> |  |
| presenceConfig.state | <code>string</code> | One of 'available', 'unavailable', 'away', 'busy' |
| presenceConfig.alias | <code>string</code> | An alias to be associated with the presence record |
| presenceConfig.userDefines | <code>array</code> | Array of userdefined objects associated w/ presence |

<a name="module_rtcomm.EndpointProvider+updateQueues"></a>
#### endpointProvider.updateQueues()
Update queues from server

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
**Emits**: <code>[queueupdate](#module_rtcomm.EndpointProvider+event_queueupdate)</code>  
<a name="module_rtcomm.EndpointProvider+joinQueue"></a>
#### endpointProvider.joinQueue(queueid) ⇒ <code>boolean</code>
Join a Session Queue
<p>
A Session Queue is a subscription to a Shared Topic.  By joining a queue, it enables
the all RtcommEndpoints to be 'available' to receive an inbound request from the queue topic.
Generally, this could be used for an Agent scenario where many endpoints have joined the 
queue, but only 1 endpoint will receive the inbound request.  
</p>

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
**Returns**: <code>boolean</code> - Queue Join successful  
**Throws**:

- <code>Error</code> Unable to find Queue specified


| Param | Type | Description |
| --- | --- | --- |
| queueid | <code>string</code> | Id of a queue to join. |

<a name="module_rtcomm.EndpointProvider+leaveQueue"></a>
#### endpointProvider.leaveQueue(queueid)
Leave a queue

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  

| Param | Type | Description |
| --- | --- | --- |
| queueid | <code>string</code> | Id of a queue to leave. |

<a name="module_rtcomm.EndpointProvider+leaveAllQueues"></a>
#### endpointProvider.leaveAllQueues()
Leave all queues currently joined

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
<a name="module_rtcomm.EndpointProvider+getAllQueues"></a>
#### endpointProvider.getAllQueues() ⇒ <code>object</code>
List Available Session Queues

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
**Returns**: <code>object</code> - Object keyed on QueueID. The value is a Queue Object
that can be used to determine is the queue is active or not.  
<a name="module_rtcomm.EndpointProvider+getUserID"></a>
#### endpointProvider.getUserID()
Return the userID the EndpointProvider is using

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
<a name="module_rtcomm.EndpointProvider+getEndpointConnection"></a>
#### endpointProvider.getEndpointConnection()
Return the endpointConnection the EndpointProvider is using

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
<a name="module_rtcomm.EndpointProvider+setLogLevel"></a>
#### endpointProvider.setLogLevel(INFO,)
Set LogLevel

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  

| Param | Type | Description |
| --- | --- | --- |
| INFO, | <code>string</code> | MESSAGE, DEBUG, TRACE |

<a name="module_rtcomm.EndpointProvider+getLogLevel"></a>
#### endpointProvider.getLogLevel() ⇒ <code>string</code>
Return  LogLevel

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
**Returns**: <code>string</code> - INFO, MESSAGE, DEBUG, TRACE  
<a name="module_rtcomm.EndpointProvider+endpoints"></a>
#### endpointProvider.endpoints() ⇒ <code>Array</code>
Array of [RtcommEndpoint](#module_rtcomm.RtcommEndpoint) objects that 
are associated with this  EndpointProvider

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
**Returns**: <code>Array</code> - Array of [RtcommEndpoint](#module_rtcomm.RtcommEndpoint)  
<a name="module_rtcomm.EndpointProvider+currentState"></a>
#### endpointProvider.currentState()
Return object indicating state of EndpointProvider 
 *NOTE* Generally used for debugging purposes

**Kind**: instance method of <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
<a name="module_rtcomm.EndpointProvider+event_newendpoint"></a>
#### "newendpoint"
A new RtcommEndpoint was created from an inbound

**Kind**: event emitted by <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
**Properties**

| Type |
| --- |
| <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code> | 

<a name="module_rtcomm.EndpointProvider+event_queueupdate"></a>
#### "queueupdate"
The Session Queue was updated from the server

**Kind**: event emitted by <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
**Properties**

| Type |
| --- |
| <code>module:rtcomm.Queues</code> | 

<a name="module_rtcomm.EndpointProvider+event_presence_updated"></a>
#### "presence_updated"
The Presence was Updated

**Kind**: event emitted by <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
**Properties**

| Type |
| --- |
| <code>module:rtcomm.PresenceMonitor.presenceData</code> | 

<a name="module_rtcomm.EndpointProvider+event_reset"></a>
#### "reset"
The endpoint Provider has reset.  Usually due to another peer logging in with the same presence. 
The event has a 'reason' property indicating why the EndpointProvider was reset.

**Kind**: event emitted by <code>[EndpointProvider](#module_rtcomm.EndpointProvider)</code>  
**Properties**

| Type |
| --- |
| <code>module:reason</code> | 

<a name="module_rtcomm.MqttEndpoint"></a>
### rtcomm.MqttEndpoint ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
**Kind**: static class of <code>[rtcomm](#module_rtcomm)</code>  
**Extends:** <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>  

* [.MqttEndpoint](#module_rtcomm.MqttEndpoint) ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
  * [new MqttEndpoint()](#new_module_rtcomm.MqttEndpoint_new)
  * [.subscribe(topic)](#module_rtcomm.MqttEndpoint+subscribe)
  * [.unsubscribe(topic)](#module_rtcomm.MqttEndpoint+unsubscribe)
  * [.publish(topic, message)](#module_rtcomm.MqttEndpoint+publish)
  * [.destroy()](#module_rtcomm.MqttEndpoint+destroy)

<a name="new_module_rtcomm.MqttEndpoint_new"></a>
#### new MqttEndpoint()
This object should only be created with the [getRtcommEndpoint](#module_rtcomm.EndpointProvider+getMqttEndpoint) function.
 <p>
 The MqttEndpoint object provides an interface to directly subscribe and publish MQTT messages.

<a name="module_rtcomm.MqttEndpoint+subscribe"></a>
#### mqttEndpoint.subscribe(topic)
subscribe to a topic

**Kind**: instance method of <code>[MqttEndpoint](#module_rtcomm.MqttEndpoint)</code>  

| Param | Type | Description |
| --- | --- | --- |
| topic | <code>string</code> | A string that represents an MQTT topic |

<a name="module_rtcomm.MqttEndpoint+unsubscribe"></a>
#### mqttEndpoint.unsubscribe(topic)
unsubscribe from  a topic

**Kind**: instance method of <code>[MqttEndpoint](#module_rtcomm.MqttEndpoint)</code>  

| Param | Type | Description |
| --- | --- | --- |
| topic | <code>string</code> | A string that represents an MQTT topic |

<a name="module_rtcomm.MqttEndpoint+publish"></a>
#### mqttEndpoint.publish(topic, message)
publish a message to topic

**Kind**: instance method of <code>[MqttEndpoint](#module_rtcomm.MqttEndpoint)</code>  

| Param | Type | Description |
| --- | --- | --- |
| topic | <code>string</code> | A string that represents an MQTT topic |
| message | <code>string</code> | a String that is a message to be published |

<a name="module_rtcomm.MqttEndpoint+destroy"></a>
#### mqttEndpoint.destroy()
Destroy the MqttEndpoint

**Kind**: instance method of <code>[MqttEndpoint](#module_rtcomm.MqttEndpoint)</code>  
<a name="module_rtcomm.PresenceMonitor"></a>
### rtcomm.PresenceMonitor ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
**Kind**: static class of <code>[rtcomm](#module_rtcomm)</code>  
**Extends:** <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>  
**Emits**: <code>[updated](#module_rtcomm.PresenceMonitor+event_updated)</code>  

* [.PresenceMonitor](#module_rtcomm.PresenceMonitor) ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
  * [new PresenceMonitor()](#new_module_rtcomm.PresenceMonitor_new)
  * _instance_
    * [.add(topic)](#module_rtcomm.PresenceMonitor+add)
    * [.remove(topic)](#module_rtcomm.PresenceMonitor+remove)
    * [.getPresenceData()](#module_rtcomm.PresenceMonitor+getPresenceData) ⇒ <code>[array.&lt;PresenceNode&gt;](#module_rtcomm.PresenceMonitor.PresenceNode)</code>
    * [.getRootNode(topic)](#module_rtcomm.PresenceMonitor+getRootNode) ⇒ <code>PresenceNode</code>
    * [.destroy()](#module_rtcomm.PresenceMonitor+destroy)
    * ["updated"](#module_rtcomm.PresenceMonitor+event_updated)
  * _static_
    * [.PresenceNode](#module_rtcomm.PresenceMonitor.PresenceNode)
      * [.objName](#module_rtcomm.PresenceMonitor.PresenceNode+objName)
      * [.name](#module_rtcomm.PresenceMonitor.PresenceNode+name)
      * [.record](#module_rtcomm.PresenceMonitor.PresenceNode+record)
      * [.addressTopic](#module_rtcomm.PresenceMonitor.PresenceNode+addressTopic)
      * [.presenceTopic](#module_rtcomm.PresenceMonitor.PresenceNode+presenceTopic)
      * [.nodes](#module_rtcomm.PresenceMonitor.PresenceNode+nodes)
      * [.id](#module_rtcomm.PresenceMonitor.PresenceNode+id)

<a name="new_module_rtcomm.PresenceMonitor_new"></a>
#### new PresenceMonitor()
This object can only be created with the [getPresenceMonitor](#module_rtcomm.EndpointProvider+getPresenceMonitor) function.
 <p>

The PresenceMonitor object provides an interface for the UI Developer to monitor presence of
other EndpointProviders that have published their presence w/ the
[publishPresence](#module_rtcomm.EndpointProvider+publishPresence) function.

Once created, it is necessary to 'add' a topic to monitor.  This topic can be nested and will 
look something like: 'us/agents' in order to monitor the presence of agents in the US.  

This can go as deep as necessary.

The presenceData is kept up to date in the PresenceMonitor.getPresenceData() object.

**Example**  
```js
// After creating and initializing the EndpointProvider (EP)

var presenceMonitor = EP.getPresenceMonitor();
presenceMonitor.add('us/agents');
var presenceData = presenceMonitor.getPresenceData();
```
<a name="module_rtcomm.PresenceMonitor+add"></a>
#### presenceMonitor.add(topic)
Add a topic to monitor presence on

**Kind**: instance method of <code>[PresenceMonitor](#module_rtcomm.PresenceMonitor)</code>  

| Param | Type | Description |
| --- | --- | --- |
| topic | <code>string</code> | A topic/group to monitor, ex. 'us/agents' |

<a name="module_rtcomm.PresenceMonitor+remove"></a>
#### presenceMonitor.remove(topic)
Remove a topic to monitor

**Kind**: instance method of <code>[PresenceMonitor](#module_rtcomm.PresenceMonitor)</code>  

| Param | Type | Description |
| --- | --- | --- |
| topic | <code>string</code> | A topic/group to monitor, ex. 'us/agents' |

<a name="module_rtcomm.PresenceMonitor+getPresenceData"></a>
#### presenceMonitor.getPresenceData() ⇒ <code>[array.&lt;PresenceNode&gt;](#module_rtcomm.PresenceMonitor.PresenceNode)</code>
Get an array representing the presence data

**Kind**: instance method of <code>[PresenceMonitor](#module_rtcomm.PresenceMonitor)</code>  
**Returns**: <code>[array.&lt;PresenceNode&gt;](#module_rtcomm.PresenceMonitor.PresenceNode)</code> - PresenceData  
<a name="module_rtcomm.PresenceMonitor+getRootNode"></a>
#### presenceMonitor.getRootNode(topic) ⇒ <code>PresenceNode</code>
Return the root presenceNode if it exists.

**Kind**: instance method of <code>[PresenceMonitor](#module_rtcomm.PresenceMonitor)</code>  
**Returns**: <code>PresenceNode</code> - The root PresenceNode for a topic (if it already exists)  

| Param | Type |
| --- | --- |
| topic | <code>string</code> | 

<a name="module_rtcomm.PresenceMonitor+destroy"></a>
#### presenceMonitor.destroy()
Destroy the PresenceMonitor 
 Unsubscribes from presence topics

**Kind**: instance method of <code>[PresenceMonitor](#module_rtcomm.PresenceMonitor)</code>  
<a name="module_rtcomm.PresenceMonitor+event_updated"></a>
#### "updated"
The presenceData has been updated.

**Kind**: event emitted by <code>[PresenceMonitor](#module_rtcomm.PresenceMonitor)</code>  
**Properties**

| Type |
| --- |
| <code>module:rtcomm.presenceData</code> | 

<a name="module_rtcomm.PresenceMonitor.PresenceNode"></a>
#### PresenceMonitor.PresenceNode
**Kind**: static class of <code>[PresenceMonitor](#module_rtcomm.PresenceMonitor)</code>  

  * [.PresenceNode](#module_rtcomm.PresenceMonitor.PresenceNode)
    * [.objName](#module_rtcomm.PresenceMonitor.PresenceNode+objName)
    * [.name](#module_rtcomm.PresenceMonitor.PresenceNode+name)
    * [.record](#module_rtcomm.PresenceMonitor.PresenceNode+record)
    * [.addressTopic](#module_rtcomm.PresenceMonitor.PresenceNode+addressTopic)
    * [.presenceTopic](#module_rtcomm.PresenceMonitor.PresenceNode+presenceTopic)
    * [.nodes](#module_rtcomm.PresenceMonitor.PresenceNode+nodes)
    * [.id](#module_rtcomm.PresenceMonitor.PresenceNode+id)

<a name="module_rtcomm.PresenceMonitor.PresenceNode+objName"></a>
##### presenceNode.objName
Object Name

**Kind**: instance property of <code>[PresenceNode](#module_rtcomm.PresenceMonitor.PresenceNode)</code>  
**Read only**: true  
<a name="module_rtcomm.PresenceMonitor.PresenceNode+name"></a>
##### presenceNode.name
Node Name

**Kind**: instance property of <code>[PresenceNode](#module_rtcomm.PresenceMonitor.PresenceNode)</code>  
**Read only**: true  
<a name="module_rtcomm.PresenceMonitor.PresenceNode+record"></a>
##### presenceNode.record
If it is a final record (rather than a tree node)

**Kind**: instance property of <code>[PresenceNode](#module_rtcomm.PresenceMonitor.PresenceNode)</code>  
**Read only**: true  
<a name="module_rtcomm.PresenceMonitor.PresenceNode+addressTopic"></a>
##### presenceNode.addressTopic
Address Topic (topic to contact another endpoint)

**Kind**: instance property of <code>[PresenceNode](#module_rtcomm.PresenceMonitor.PresenceNode)</code>  
**Read only**: true  
<a name="module_rtcomm.PresenceMonitor.PresenceNode+presenceTopic"></a>
##### presenceNode.presenceTopic
Presence Topic (topic to presence is published to)

**Kind**: instance property of <code>[PresenceNode](#module_rtcomm.PresenceMonitor.PresenceNode)</code>  
**Read only**: true  
<a name="module_rtcomm.PresenceMonitor.PresenceNode+nodes"></a>
##### presenceNode.nodes
Sub Presence Nodes if present

**Kind**: instance property of <code>[PresenceNode](#module_rtcomm.PresenceMonitor.PresenceNode)</code>  
**Read only**: true  
<a name="module_rtcomm.PresenceMonitor.PresenceNode+id"></a>
##### presenceNode.id
Id (same as name)

**Kind**: instance property of <code>[PresenceNode](#module_rtcomm.PresenceMonitor.PresenceNode)</code>  
**Read only**: true  
<a name="module_rtcomm.RtcommEndpoint"></a>
### rtcomm.RtcommEndpoint ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
**Kind**: static class of <code>[rtcomm](#module_rtcomm)</code>  
**Extends:** <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>  

* [.RtcommEndpoint](#module_rtcomm.RtcommEndpoint) ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
  * [new RtcommEndpoint()](#new_module_rtcomm.RtcommEndpoint_new)
  * _instance_
    * [.webrtc](#module_rtcomm.RtcommEndpoint+webrtc) : <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>
    * [.chat](#module_rtcomm.RtcommEndpoint+chat) : <code>[Chat](#module_rtcomm.RtcommEndpoint.Chat)</code>
    * [.available()](#module_rtcomm.RtcommEndpoint+available) ⇒ <code>boolean</code>
    * [.connect(endpoint)](#module_rtcomm.RtcommEndpoint+connect)
    * [.disconnect()](#module_rtcomm.RtcommEndpoint+disconnect)
    * [.accept(callback)](#module_rtcomm.RtcommEndpoint+accept) ⇒ <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>
    * [.reject()](#module_rtcomm.RtcommEndpoint+reject)
    * [.getUserID()](#module_rtcomm.RtcommEndpoint+getUserID) ⇒ <code>string</code>
    * [.ready()](#module_rtcomm.RtcommEndpoint+ready) ⇒ <code>boolean</code>
    * [.sessionStarted()](#module_rtcomm.RtcommEndpoint+sessionStarted) ⇒ <code>boolean</code>
    * [.sessionStopped()](#module_rtcomm.RtcommEndpoint+sessionStopped) ⇒ <code>boolean</code>
    * [.getRemoteEndpointID()](#module_rtcomm.RtcommEndpoint+getRemoteEndpointID) ⇒ <code>string</code>
    * [.getLocalEndpointID()](#module_rtcomm.RtcommEndpoint+getLocalEndpointID) ⇒ <code>string</code>
    * [.destroy()](#module_rtcomm.RtcommEndpoint+destroy)
    * ["session:started"](#module_rtcomm.RtcommEndpoint+session_started)
    * ["session:refer"](#module_rtcomm.RtcommEndpoint+session_refer)
    * ["session:ringing"](#module_rtcomm.RtcommEndpoint+session_ringing)
    * ["session:queued"](#module_rtcomm.RtcommEndpoint+session_queued)
    * ["session:ringing"](#module_rtcomm.RtcommEndpoint+session_ringing)
    * ["session:alerting"](#module_rtcomm.RtcommEndpoint+session_alerting)
    * ["session:failed"](#module_rtcomm.RtcommEndpoint+session_failed)
    * ["session:stopped"](#module_rtcomm.RtcommEndpoint+session_stopped)
    * ["webrtc:connected"](#module_rtcomm.RtcommEndpoint+webrtc_connected)
    * ["webrtc:disconnected"](#module_rtcomm.RtcommEndpoint+webrtc_disconnected)
    * ["webrtc:remotemuted"](#module_rtcomm.RtcommEndpoint+webrtc_remotemuted)
    * ["webrtc:failed"](#module_rtcomm.RtcommEndpoint+webrtc_failed)
    * ["chat:message"](#module_rtcomm.RtcommEndpoint+chat_message)
    * ["chat:connected"](#module_rtcomm.RtcommEndpoint+chat_connected)
    * ["chat:disconnected"](#module_rtcomm.RtcommEndpoint+chat_disconnected)
    * ["destroyed"](#module_rtcomm.RtcommEndpoint+event_destroyed)
    * ["onetimemessage"](#module_rtcomm.RtcommEndpoint+event_onetimemessage)
  * _static_
    * [.Chat](#module_rtcomm.RtcommEndpoint.Chat) ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
      * [new Chat()](#new_module_rtcomm.RtcommEndpoint.Chat_new)
      * [.enable(message)](#module_rtcomm.RtcommEndpoint.Chat+enable)
      * [.accept()](#module_rtcomm.RtcommEndpoint.Chat+accept)
      * [.reject()](#module_rtcomm.RtcommEndpoint.Chat+reject)
      * [.disable()](#module_rtcomm.RtcommEndpoint.Chat+disable)
      * [.send(message)](#module_rtcomm.RtcommEndpoint.Chat+send)
    * [.PhoneRTCConnection](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection) ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
      * [new PhoneRTCConnection()](#new_module_rtcomm.RtcommEndpoint.PhoneRTCConnection_new)
      * [.enable([config])](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+enable)
      * [.disable()](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+disable)
      * [.enabled()](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+enabled) ⇒ <code>boolean</code>
      * [.accept()](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+accept)
      * [.reject()](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+reject)
      * [.getState()](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+getState)
      * [.setBroadcast(broadcast)](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setBroadcast)
      * [.setMediaIn(value)](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setMediaIn)
      * [.setMediaOut(value)](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setMediaOut)
      * [.setLocalMedia([config], [callback])](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setLocalMedia)
    * [.WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection) ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
      * [new WebRTCConnection()](#new_module_rtcomm.RtcommEndpoint.WebRTCConnection_new)
      * _instance_
        * [.disable()](#module_rtcomm.RtcommEndpoint.WebRTCConnection+disable)
        * [.enabled()](#module_rtcomm.RtcommEndpoint.WebRTCConnection+enabled) ⇒ <code>boolean</code>
        * [.accept(callback)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+accept)
        * [.reject()](#module_rtcomm.RtcommEndpoint.WebRTCConnection+reject)
        * [.getState()](#module_rtcomm.RtcommEndpoint.WebRTCConnection+getState)
        * [.setBroadcast(broadcast)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+setBroadcast)
        * [.mute([audio or video])](#module_rtcomm.RtcommEndpoint.WebRTCConnection+mute)
        * [.unmute([audio or video])](#module_rtcomm.RtcommEndpoint.WebRTCConnection+unmute)
        * [.setMediaIn(value)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+setMediaIn)
        * [.setMediaOut(value)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+setMediaOut)
        * [.setLocalMedia([config], callback)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+setLocalMedia)
        * [.enableLocalAV(options, callback)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+enableLocalAV)
      * _inner_
        * [~webrtcConfig](#module_rtcomm.RtcommEndpoint.WebRTCConnection..webrtcConfig) : <code>object</code>
        * [~callback](#module_rtcomm.RtcommEndpoint.WebRTCConnection..callback) : <code>function</code>
  * _inner_
    * [~config](#module_rtcomm.RtcommEndpoint..config) : <code>object</code>
    * [~Event](#module_rtcomm.RtcommEndpoint..Event) : <code>Object</code>

<a name="new_module_rtcomm.RtcommEndpoint_new"></a>
#### new RtcommEndpoint()
This object can only be created with the [getRtcommEndpoint](#module_rtcomm.EndpointProvider+getRtcommEndpoint) function.
 <p>
 The RtcommEndpoint object provides an interface for the UI Developer to attach 
 Video and Audio input/output.  Essentially mapping a broadcast stream(a MediaStream that
 is intended to be sent) to a RTCPeerConnection output stream.   When an inbound stream
 is added to a RTCPeerConnection, then this also informs the RTCPeerConnection
 where to send that stream in the User Interface.
 <p>
 See the example under [getRtcommEndpoint](#module_rtcomm.EndpointProvider+getRtcommEndpoint)

<a name="module_rtcomm.RtcommEndpoint+webrtc"></a>
#### rtcommEndpoint.webrtc : <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>
The attached [WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection) object 
if enabled null if not enabled

**Kind**: instance property of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Read only**: true  
<a name="module_rtcomm.RtcommEndpoint+chat"></a>
#### rtcommEndpoint.chat : <code>[Chat](#module_rtcomm.RtcommEndpoint.Chat)</code>
The attached [Chat](#module_rtcomm.RtcommEndpoint.Chat) object 
if enabled null if not enabled

**Kind**: instance property of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Read only**: true  
<a name="module_rtcomm.RtcommEndpoint+available"></a>
#### rtcommEndpoint.available() ⇒ <code>boolean</code>
Endpoint is available to accept an incoming call

**Kind**: instance method of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
<a name="module_rtcomm.RtcommEndpoint+connect"></a>
#### rtcommEndpoint.connect(endpoint)
Connect to another endpoint.  Depending on what is enabled, it may also start
a chat connection or a webrtc connection.
<p>
If webrtc is enabled by calling webrtc.enable() then the initial connect will 
also generate an Offer to the remote endpoint. <br>
If chat is enabled, an initial message will be sent in the session as well.
</p>

**Kind**: instance method of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  

| Param | Type | Description |
| --- | --- | --- |
| endpoint | <code>string</code> &#124; <code>object</code> | Remote ID of endpoint to connect. |

<a name="module_rtcomm.RtcommEndpoint+disconnect"></a>
#### rtcommEndpoint.disconnect()
Disconnect the endpoint from a remote endpoint.

**Kind**: instance method of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
<a name="module_rtcomm.RtcommEndpoint+accept"></a>
#### rtcommEndpoint.accept(callback) ⇒ <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>
Accept an inbound request.  This is typically called after a 
[session:alerting](#module_rtcomm.RtcommEndpoint+session_alerting) event

**Kind**: instance method of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>[callback](#module_rtcomm.RtcommEndpoint.WebRTCConnection..callback)</code> | The callback when accept is complete. |

<a name="module_rtcomm.RtcommEndpoint+reject"></a>
#### rtcommEndpoint.reject()
Reject an inbound request.  This is typically called after a 
[session:alerting](#module_rtcomm.RtcommEndpoint+session_alerting) event

**Kind**: instance method of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
<a name="module_rtcomm.RtcommEndpoint+getUserID"></a>
#### rtcommEndpoint.getUserID() ⇒ <code>string</code>
Return user id

**Kind**: instance method of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Returns**: <code>string</code> - Local UserID that endpoint is using  
<a name="module_rtcomm.RtcommEndpoint+ready"></a>
#### rtcommEndpoint.ready() ⇒ <code>boolean</code>
Endpoint is ready to connect

**Kind**: instance method of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
<a name="module_rtcomm.RtcommEndpoint+sessionStarted"></a>
#### rtcommEndpoint.sessionStarted() ⇒ <code>boolean</code>
The Signaling Session is started

**Kind**: instance method of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
<a name="module_rtcomm.RtcommEndpoint+sessionStopped"></a>
#### rtcommEndpoint.sessionStopped() ⇒ <code>boolean</code>
The Signaling Session does not exist or is stopped

**Kind**: instance method of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
<a name="module_rtcomm.RtcommEndpoint+getRemoteEndpointID"></a>
#### rtcommEndpoint.getRemoteEndpointID() ⇒ <code>string</code>
Remote EndpointID this endpoint is connected to.

**Kind**: instance method of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
<a name="module_rtcomm.RtcommEndpoint+getLocalEndpointID"></a>
#### rtcommEndpoint.getLocalEndpointID() ⇒ <code>string</code>
Local EndpointID this endpoint is using.

**Kind**: instance method of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
<a name="module_rtcomm.RtcommEndpoint+destroy"></a>
#### rtcommEndpoint.destroy()
Destroy this endpoint.  Cleans up everything and disconnects any and all connections

**Kind**: instance method of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
<a name="module_rtcomm.RtcommEndpoint+session_started"></a>
#### "session:started"
A signaling session to a peer has been established

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[Event](#module_rtcomm.RtcommEndpoint..Event)</code> | 

<a name="module_rtcomm.RtcommEndpoint+session_refer"></a>
#### "session:refer"
An inbound request to establish a call via 
3PCC was initiated

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[Event](#module_rtcomm.RtcommEndpoint..Event)</code> | 

<a name="module_rtcomm.RtcommEndpoint+session_ringing"></a>
#### "session:ringing"
A peer has been reached, but not connected (inbound/outound)

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[Event](#module_rtcomm.RtcommEndpoint..Event)</code> | 

<a name="module_rtcomm.RtcommEndpoint+session_queued"></a>
#### "session:queued"
A Queue has been contacted and we are waiting for a response.

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[Event](#module_rtcomm.RtcommEndpoint..Event)</code> | 

<a name="module_rtcomm.RtcommEndpoint+session_ringing"></a>
#### "session:ringing"
A peer has been reached, but not connected (inbound/outound)

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[Event](#module_rtcomm.RtcommEndpoint..Event)</code> | 

<a name="module_rtcomm.RtcommEndpoint+session_alerting"></a>
#### "session:alerting"
An inbound connection is being requested.

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[Event](#module_rtcomm.RtcommEndpoint..Event)</code> | 

<a name="module_rtcomm.RtcommEndpoint+session_failed"></a>
#### "session:failed"
A failure occurred establishing the session (check reason)

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[Event](#module_rtcomm.RtcommEndpoint..Event)</code> | 

<a name="module_rtcomm.RtcommEndpoint+session_stopped"></a>
#### "session:stopped"
The session has stopped

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[Event](#module_rtcomm.RtcommEndpoint..Event)</code> | 

<a name="module_rtcomm.RtcommEndpoint+webrtc_connected"></a>
#### "webrtc:connected"
A PeerConnection to a peer has been established

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[Event](#module_rtcomm.RtcommEndpoint..Event)</code> | 

<a name="module_rtcomm.RtcommEndpoint+webrtc_disconnected"></a>
#### "webrtc:disconnected"
The connection to a peer has been closed

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[Event](#module_rtcomm.RtcommEndpoint..Event)</code> | 

<a name="module_rtcomm.RtcommEndpoint+webrtc_remotemuted"></a>
#### "webrtc:remotemuted"
The remote peer muted their stream

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Additional | <code>[Event](#module_rtcomm.RtcommEndpoint..Event)</code> | properties of the Event Object:  label: label of the stream  audio: boolean indicating muted(false) or not(true)  video: boolean indicating muted(false) or not(true) |

<a name="module_rtcomm.RtcommEndpoint+webrtc_failed"></a>
#### "webrtc:failed"
Creating the connection to a peer failed

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[Event](#module_rtcomm.RtcommEndpoint..Event)</code> | 

<a name="module_rtcomm.RtcommEndpoint+chat_message"></a>
#### "chat:message"
A message has arrived from a peer

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[Event](#module_rtcomm.RtcommEndpoint..Event)</code> | 

<a name="module_rtcomm.RtcommEndpoint+chat_connected"></a>
#### "chat:connected"
A chat session to a  peer has been established

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[Event](#module_rtcomm.RtcommEndpoint..Event)</code> | 

<a name="module_rtcomm.RtcommEndpoint+chat_disconnected"></a>
#### "chat:disconnected"
The connection to a peer has been closed

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[Event](#module_rtcomm.RtcommEndpoint..Event)</code> | 

<a name="module_rtcomm.RtcommEndpoint+event_destroyed"></a>
#### "destroyed"
The endpoint has destroyed itself, clean it up.

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code> | 

<a name="module_rtcomm.RtcommEndpoint+event_onetimemessage"></a>
#### "onetimemessage"
The endpoint received a 'onetimemessage'. The content of the message
should be in the 'otm' header

**Kind**: event emitted by <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Type |
| --- |
| <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code> | 

<a name="module_rtcomm.RtcommEndpoint.Chat"></a>
#### RtcommEndpoint.Chat ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
**Kind**: static class of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Extends:** <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>  

  * [.Chat](#module_rtcomm.RtcommEndpoint.Chat) ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
    * [new Chat()](#new_module_rtcomm.RtcommEndpoint.Chat_new)
    * [.enable(message)](#module_rtcomm.RtcommEndpoint.Chat+enable)
    * [.accept()](#module_rtcomm.RtcommEndpoint.Chat+accept)
    * [.reject()](#module_rtcomm.RtcommEndpoint.Chat+reject)
    * [.disable()](#module_rtcomm.RtcommEndpoint.Chat+disable)
    * [.send(message)](#module_rtcomm.RtcommEndpoint.Chat+send)

<a name="new_module_rtcomm.RtcommEndpoint.Chat_new"></a>
##### new Chat()
A Chat is a connection from one peer to another to pass text back and forth

<a name="module_rtcomm.RtcommEndpoint.Chat+enable"></a>
##### chat.enable(message)
Send a message if connected, otherwise, 
enables chat for subsequent RtcommEndpoint.connect();

**Kind**: instance method of <code>[Chat](#module_rtcomm.RtcommEndpoint.Chat)</code>  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> | Message to send when enabled. |

<a name="module_rtcomm.RtcommEndpoint.Chat+accept"></a>
##### chat.accept()
Accept an inbound connection

**Kind**: instance method of <code>[Chat](#module_rtcomm.RtcommEndpoint.Chat)</code>  
<a name="module_rtcomm.RtcommEndpoint.Chat+reject"></a>
##### chat.reject()
Reject an inbound session

**Kind**: instance method of <code>[Chat](#module_rtcomm.RtcommEndpoint.Chat)</code>  
<a name="module_rtcomm.RtcommEndpoint.Chat+disable"></a>
##### chat.disable()
disable chat

**Kind**: instance method of <code>[Chat](#module_rtcomm.RtcommEndpoint.Chat)</code>  
<a name="module_rtcomm.RtcommEndpoint.Chat+send"></a>
##### chat.send(message)
send a chat message

**Kind**: instance method of <code>[Chat](#module_rtcomm.RtcommEndpoint.Chat)</code>  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> | Message to send |

<a name="module_rtcomm.RtcommEndpoint.PhoneRTCConnection"></a>
#### RtcommEndpoint.PhoneRTCConnection ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
**Kind**: static class of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Extends:** <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>  

  * [.PhoneRTCConnection](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection) ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
    * [new PhoneRTCConnection()](#new_module_rtcomm.RtcommEndpoint.PhoneRTCConnection_new)
    * [.enable([config])](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+enable)
    * [.disable()](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+disable)
    * [.enabled()](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+enabled) ⇒ <code>boolean</code>
    * [.accept()](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+accept)
    * [.reject()](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+reject)
    * [.getState()](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+getState)
    * [.setBroadcast(broadcast)](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setBroadcast)
    * [.setMediaIn(value)](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setMediaIn)
    * [.setMediaOut(value)](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setMediaOut)
    * [.setLocalMedia([config], [callback])](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setLocalMedia)

<a name="new_module_rtcomm.RtcommEndpoint.PhoneRTCConnection_new"></a>
##### new PhoneRTCConnection()
A PhoneRTCConnection is a shim to the cordova.phonertc plugin it replaces the WebRTCConnection
if cordova.phonertc is found.

<a name="module_rtcomm.RtcommEndpoint.PhoneRTCConnection+enable"></a>
##### phoneRTCConnection.enable([config])
enable webrtc
<p>
When enable() is called, if we are connected we will initiate a webrtc connection (generate offer)
Otherwise, call enable() prior to connect and when connect occurs it will do what is enabled...
</p>

**Kind**: instance method of <code>[PhoneRTCConnection](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [config] | <code>object</code> |  |  |
| [config.mediaIn] | <code>object</code> |  | UI component to attach inbound media stream |
| [config.mediaOut] | <code>object</code> |  | UI Component to attach outbound media stream |
| [config.broadcast] | <code>object</code> |  |  |
| [config.broadcast.audio] | <code>boolean</code> |  | Broadcast Audio |
| [config.broadcast.video] | <code>boolean</code> |  | Broadcast Video |
| [config.RTCOfferConstraints] | <code>object</code> |  | RTCPeerConnection specific config [http://w3c.github.io/webrtc-pc/](http://w3c.github.io/webrtc-pc/) |
| [config.RTCConfiguration] | <code>object</code> |  | RTCPeerConnection specific [http://w3c.github.io/webrtc-pc/](http://w3c.github.io/webrtc-pc/) |
| [config.RTCConfiguration.peerIdentity] | <code>object</code> |  |  |
| [config.lazyAV] | <code>boolean</code> | <code>true</code> | Enable AV lazily [upon connect/accept] rather than during right away |
| [config.connect] | <code>boolean</code> | <code>true</code> | Internal, do not use. |

<a name="module_rtcomm.RtcommEndpoint.PhoneRTCConnection+disable"></a>
##### phoneRTCConnection.disable()
disable webrtc 
Disconnect and reset

**Kind**: instance method of <code>[PhoneRTCConnection](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection)</code>  
<a name="module_rtcomm.RtcommEndpoint.PhoneRTCConnection+enabled"></a>
##### phoneRTCConnection.enabled() ⇒ <code>boolean</code>
PhoneRTCConnection is enabled

**Kind**: instance method of <code>[PhoneRTCConnection](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection)</code>  
<a name="module_rtcomm.RtcommEndpoint.PhoneRTCConnection+accept"></a>
##### phoneRTCConnection.accept()
Accept an inbound connection

**Kind**: instance method of <code>[PhoneRTCConnection](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection)</code>  
<a name="module_rtcomm.RtcommEndpoint.PhoneRTCConnection+reject"></a>
##### phoneRTCConnection.reject()
reject an inbound connection

**Kind**: instance method of <code>[PhoneRTCConnection](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection)</code>  
<a name="module_rtcomm.RtcommEndpoint.PhoneRTCConnection+getState"></a>
##### phoneRTCConnection.getState()
State of the WebRTC, matches an event

**Kind**: instance method of <code>[PhoneRTCConnection](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection)</code>  
<a name="module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setBroadcast"></a>
##### phoneRTCConnection.setBroadcast(broadcast)
configure broadcast

**Kind**: instance method of <code>[PhoneRTCConnection](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection)</code>  

| Param | Type |
| --- | --- |
| broadcast | <code>object</code> | 
| broadcast.audio | <code>boolean</code> | 
| broadcast.video | <code>boolean</code> | 

<a name="module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setMediaIn"></a>
##### phoneRTCConnection.setMediaIn(value)
DOM node to link the RtcommEndpoint inbound media stream to.

**Kind**: instance method of <code>[PhoneRTCConnection](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection)</code>  
**Throws**:

- Error Object does not have a src attribute


| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | DOM Endpoint with 'src' attribute like a 'video' node. |

<a name="module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setMediaOut"></a>
##### phoneRTCConnection.setMediaOut(value)
DOM Endpoint to link outbound media stream to.

**Kind**: instance method of <code>[PhoneRTCConnection](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection)</code>  
**Throws**:

- Error Object does not have a src attribute


| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | DOM Endpoint with 'src' attribute like a 'video' node. |

<a name="module_rtcomm.RtcommEndpoint.PhoneRTCConnection+setLocalMedia"></a>
##### phoneRTCConnection.setLocalMedia([config], [callback])
Apply or update the Media configuration for the webrtc object

**Kind**: instance method of <code>[PhoneRTCConnection](#module_rtcomm.RtcommEndpoint.PhoneRTCConnection)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [config] | <code>object</code> |  |
| config.enable | <code>boolean</code> |  |
| config.broadcast | <code>object</code> |  |
| config.broadcast.audio | <code>boolean</code> |  |
| config.broadcast.video | <code>boolean</code> |  |
| config.mediaIn | <code>object</code> |  |
| config.mediaOut | <code>object</code> |  |
| [callback] | <code>function</code> | callback called if getUserMedia enabled. |

<a name="module_rtcomm.RtcommEndpoint.WebRTCConnection"></a>
#### RtcommEndpoint.WebRTCConnection ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
**Kind**: static class of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Extends:** <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>  

  * [.WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection) ⇐ <code>[RtcommBaseObject](#module_rtcomm.util.RtcommBaseObject)</code>
    * [new WebRTCConnection()](#new_module_rtcomm.RtcommEndpoint.WebRTCConnection_new)
    * _instance_
      * [.disable()](#module_rtcomm.RtcommEndpoint.WebRTCConnection+disable)
      * [.enabled()](#module_rtcomm.RtcommEndpoint.WebRTCConnection+enabled) ⇒ <code>boolean</code>
      * [.accept(callback)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+accept)
      * [.reject()](#module_rtcomm.RtcommEndpoint.WebRTCConnection+reject)
      * [.getState()](#module_rtcomm.RtcommEndpoint.WebRTCConnection+getState)
      * [.setBroadcast(broadcast)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+setBroadcast)
      * [.mute([audio or video])](#module_rtcomm.RtcommEndpoint.WebRTCConnection+mute)
      * [.unmute([audio or video])](#module_rtcomm.RtcommEndpoint.WebRTCConnection+unmute)
      * [.setMediaIn(value)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+setMediaIn)
      * [.setMediaOut(value)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+setMediaOut)
      * [.setLocalMedia([config], callback)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+setLocalMedia)
      * [.enableLocalAV(options, callback)](#module_rtcomm.RtcommEndpoint.WebRTCConnection+enableLocalAV)
    * _inner_
      * [~webrtcConfig](#module_rtcomm.RtcommEndpoint.WebRTCConnection..webrtcConfig) : <code>object</code>
      * [~callback](#module_rtcomm.RtcommEndpoint.WebRTCConnection..callback) : <code>function</code>

<a name="new_module_rtcomm.RtcommEndpoint.WebRTCConnection_new"></a>
##### new WebRTCConnection()
A WebRTCConnection is a connection from one peer to another encapsulating
an RTCPeerConnection and a SigSession

<a name="module_rtcomm.RtcommEndpoint.WebRTCConnection+disable"></a>
##### webRTCConnection.disable()
disable webrtc 
Disconnect and reset

**Kind**: instance method of <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>  
<a name="module_rtcomm.RtcommEndpoint.WebRTCConnection+enabled"></a>
##### webRTCConnection.enabled() ⇒ <code>boolean</code>
WebRTCConnection is enabled

**Kind**: instance method of <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>  
<a name="module_rtcomm.RtcommEndpoint.WebRTCConnection+accept"></a>
##### webRTCConnection.accept(callback)
Accept an inbound connection

**Kind**: instance method of <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>[callback](#module_rtcomm.RtcommEndpoint.WebRTCConnection..callback)</code> | The callback when accept is complete. |

<a name="module_rtcomm.RtcommEndpoint.WebRTCConnection+reject"></a>
##### webRTCConnection.reject()
reject an inbound connection

**Kind**: instance method of <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>  
<a name="module_rtcomm.RtcommEndpoint.WebRTCConnection+getState"></a>
##### webRTCConnection.getState()
State of the WebRTC, matches an event

**Kind**: instance method of <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>  
<a name="module_rtcomm.RtcommEndpoint.WebRTCConnection+setBroadcast"></a>
##### webRTCConnection.setBroadcast(broadcast)
configure broadcast

**Kind**: instance method of <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>  

| Param | Type |
| --- | --- |
| broadcast | <code>object</code> | 
| broadcast.audio | <code>boolean</code> | 
| broadcast.video | <code>boolean</code> | 

<a name="module_rtcomm.RtcommEndpoint.WebRTCConnection+mute"></a>
##### webRTCConnection.mute([audio or video])
Mute a broadcast  (audio or video or both)

**Kind**: instance method of <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [audio or video] | <code>String</code> | By default, this will mute both audio and video if passed with no parameters. |

<a name="module_rtcomm.RtcommEndpoint.WebRTCConnection+unmute"></a>
##### webRTCConnection.unmute([audio or video])
UnMute a broadcast  (audio or video or both)

**Kind**: instance method of <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [audio or video] | <code>String</code> | By default, this will Unmute both audio and video if passed with no parameters. |

<a name="module_rtcomm.RtcommEndpoint.WebRTCConnection+setMediaIn"></a>
##### webRTCConnection.setMediaIn(value)
DOM node to link the RtcommEndpoint inbound media stream to.

**Kind**: instance method of <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>  
**Throws**:

- Error Object does not have a src attribute


| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | DOM Endpoint with 'src' attribute like a 'video' node. |

<a name="module_rtcomm.RtcommEndpoint.WebRTCConnection+setMediaOut"></a>
##### webRTCConnection.setMediaOut(value)
DOM Endpoint to link outbound media stream to.

**Kind**: instance method of <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>  
**Throws**:

- Error Object does not have a src attribute


| Param | Type | Description |
| --- | --- | --- |
| value | <code>Object</code> | DOM Endpoint with 'src' attribute like a 'video' node. |

<a name="module_rtcomm.RtcommEndpoint.WebRTCConnection+setLocalMedia"></a>
##### webRTCConnection.setLocalMedia([config], callback)
Apply or update the Media configuration for the webrtc object

**Kind**: instance method of <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [config] | <code>object</code> |  |
| config.enable | <code>boolean</code> |  |
| config.broadcast | <code>object</code> |  |
| config.broadcast.audio | <code>boolean</code> |  |
| config.broadcast.video | <code>boolean</code> |  |
| config.mediaIn | <code>object</code> |  |
| config.mediaOut | <code>object</code> |  |
| callback | <code>[callback](#module_rtcomm.RtcommEndpoint.WebRTCConnection..callback)</code> | The callback when setLocalMedia is complete. |

<a name="module_rtcomm.RtcommEndpoint.WebRTCConnection+enableLocalAV"></a>
##### webRTCConnection.enableLocalAV(options, callback)
Enable Local Audio/Video and attach it to the connection

Generally called through setLocalMedia({enable:true})

**Kind**: instance method of <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>object</code> |  |
| options.audio | <code>boolean</code> |  |
| options.video | <code>boolean</code> |  |
| callback | <code>[callback](#module_rtcomm.RtcommEndpoint.WebRTCConnection..callback)</code> | The callback when function is complete. |

<a name="module_rtcomm.RtcommEndpoint.WebRTCConnection..webrtcConfig"></a>
##### WebRTCConnection~webrtcConfig : <code>object</code>
**Kind**: inner typedef of <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| mediaIn | <code>object</code> |  | UI component to attach inbound media stream |
| mediaOut | <code>object</code> |  | UI Component to attach outbound media stream |
| broadcast | <code>object</code> |  |  |
| broadcast.audio | <code>boolean</code> |  | Broadcast Audio |
| broadcast.video | <code>boolean</code> |  | Broadcast Video |
| RTCOfferConstraints | <code>object</code> |  | RTCPeerConnection specific config [http://w3c.github.io/webrtc-pc/](http://w3c.github.io/webrtc-pc/) |
| RTCConfiguration | <code>object</code> |  | RTCPeerConnection specific [http://w3c.github.io/webrtc-pc/](http://w3c.github.io/webrtc-pc/) |
| RTCConfiguration.peerIdentity | <code>object</code> |  |  |
| trickleICE | <code>boolean</code> | <code>true</code> | Enable/disable ice trickling |
| iceServers | <code>Array</code> |  | Array of strings that represent ICE Servers. |
| lazyAV | <code>boolean</code> | <code>true</code> | Enable AV lazily [upon connect/accept] rather than during right away |
| connect | <code>boolean</code> | <code>true</code> | Internal, do not use. |

<a name="module_rtcomm.RtcommEndpoint.WebRTCConnection..callback"></a>
##### WebRTCConnection~callback : <code>function</code>
This callback is displayed as a global member.

**Kind**: inner typedef of <code>[WebRTCConnection](#module_rtcomm.RtcommEndpoint.WebRTCConnection)</code>  

| Param | Type | Description |
| --- | --- | --- |
| success | <code>boolean</code> &#124; <code>MediaStream</code> | True or a MediaStream if successful |
| message | <code>string</code> | Empty if success evaluates to true, otherwise failure reason. |

<a name="module_rtcomm.RtcommEndpoint..config"></a>
#### RtcommEndpoint~config : <code>object</code>
**Kind**: inner typedef of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| autoEnable | <code>boolean</code> | <code>false</code> | Automatically enable webrtc/chat upon connect if feature is supported (webrtc/chat = true); |
| userid | <code>string</code> | <code>null</code> | UserID the endpoint will use (generally provided by the EndpointProvider |
| appContext | <code>string</code> | <code>null</code> | UI Component to attach outbound media stream |
| ringtone | <code>string</code> | <code>null</code> | Path to a  ringtone to play when we are ringing on inbound call |
| ringbacktone | <code>string</code> | <code>null</code> | path to a ringbacktone to play on outbound call |
| webrtc | <code>boolean</code> | <code>true</code> | Whether the endpoint supports webrtc |
| webrtcConfig | <code>[webrtcConfig](#module_rtcomm.RtcommEndpoint.WebRTCConnection..webrtcConfig)</code> |  | Object to configure webrtc with (rather than on enable) |
| chat | <code>boolean</code> | <code>true</code> | Wehther the endpoint supports chat |
| chatConfig | <code>module:rtcomm.RtcommEndpoint.WebRTCConnection~chatConfig</code> |  | object to pre-configure chat with (rather than on enable) |

<a name="module_rtcomm.RtcommEndpoint..Event"></a>
#### RtcommEndpoint~Event : <code>Object</code>
RtcommEndpoint Event type

**Kind**: inner typedef of <code>[RtcommEndpoint](#module_rtcomm.RtcommEndpoint)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| eventName | <code>name</code> |  |
| endpointObject | <code>object</code> | an object passed with the event |
| reason | <code>string</code> | Used for failure messages |
| protocols | <code>string</code> | Used for alerting messages |
| message | <code>object</code> | Used for chat:message and session:alerting |

