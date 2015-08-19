<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: RtcommEndpoint</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="module-rtcomm.html">rtcomm</a>.</span>
RtcommEndpoint
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="RtcommEndpoint"><span class="type-signature"></span>new RtcommEndpoint<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>This object can only be created with the <a href="module-rtcomm.EndpointProvider.html#getRtcommEndpoint"><code>getRtcommEndpoint</code></a> function.
</p><p>
The RtcommEndpoint object provides an interface for the UI Developer to attach
Video and Audio input/output.  Essentially mapping a broadcast stream(a MediaStream that
is intended to be sent) to a RTCPeerConnection output stream.   When an inbound stream
is added to a RTCPeerConnection, then this also informs the RTCPeerConnection
where to send that stream in the User Interface.
</p><p>
See the example under <a href="module-rtcomm.EndpointProvider.html#getRtcommEndpoint"><code>getRtcommEndpoint</code></a></p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2631">lineno 2631</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Extends</h3>
<ul>
<li><a href="module-rtcomm.util.RtcommBaseObject.html">module:rtcomm.util.RtcommBaseObject</a></li>
</ul>
<h3 class="subsection-title">Classes</h3>
<dl>
<dt><a href="module-rtcomm.RtcommEndpoint.Chat.html">Chat</a></dt>
<dd></dd>
<dt><a href="module-rtcomm.RtcommEndpoint.PhoneRTCConnection.html">PhoneRTCConnection</a></dt>
<dd></dd>
<dt><a href="module-rtcomm.RtcommEndpoint.WebRTCConnection.html">WebRTCConnection</a></dt>
<dd></dd>
</dl>
<h3 class="subsection-title">Members</h3>
<dl>
<dt>
<h4 class="name" id="chat"><span class="type-signature">&lt;readonly> </span>chat<span class="type-signature"> :<a href="module-rtcomm.RtcommEndpoint.Chat.html">module:rtcomm.RtcommEndpoint.Chat</a></span></h4>
</dt>
<dd>
<div class="description">
<p>The attached <a href="module-rtcomm.RtcommEndpoint.Chat.html"><code>module:rtcomm.RtcommEndpoint.Chat</code></a> object
if enabled null if not enabled</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.Chat.html">module:rtcomm.RtcommEndpoint.Chat</a></span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2719">lineno 2719</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="webrtc"><span class="type-signature">&lt;readonly> </span>webrtc<span class="type-signature"> :<a href="module-rtcomm.RtcommEndpoint.WebRTCConnection.html">module:rtcomm.RtcommEndpoint.WebRTCConnection</a></span></h4>
</dt>
<dd>
<div class="description">
<p>The attached <a href="module-rtcomm.RtcommEndpoint.WebRTCConnection.html"><code>module:rtcomm.RtcommEndpoint.WebRTCConnection</code></a> object
if enabled null if not enabled</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.WebRTCConnection.html">module:rtcomm.RtcommEndpoint.WebRTCConnection</a></span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2711">lineno 2711</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="accept"><span class="type-signature"></span>accept<span class="signature">(callback)</span><span class="type-signature"> &rarr; {<a href="module-rtcomm.RtcommEndpoint.html">module:rtcomm.RtcommEndpoint</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Accept an inbound request.  This is typically called after a
<a href="module-rtcomm.RtcommEndpoint.html#event:session:alerting"><code>session:alerting</code></a> event</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.WebRTCConnection.html#callback">module:rtcomm.RtcommEndpoint.WebRTCConnection~callback</a></span>
</td>
<td class="description last"><p>The callback when accept is complete.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3151">lineno 3151</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html">module:rtcomm.RtcommEndpoint</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="available"><span class="type-signature"></span>available<span class="signature">()</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>Endpoint is available to accept an incoming call</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3069">lineno 3069</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="connect"><span class="type-signature"></span>connect<span class="signature">(endpoint)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Connect to another endpoint.  Depending on what is enabled, it may also start
a chat connection or a webrtc connection.</p>
<p>
If webrtc is enabled by calling webrtc.enable() then the initial connect will
also generate an Offer to the remote endpoint. <br>
If chat is enabled, an initial message will be sent in the session as well.
</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>endpoint</code></td>
<td class="type">
<span class="param-type">string</span>
|
<span class="param-type">object</span>
</td>
<td class="description last"><p>Remote ID of endpoint to connect.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3092">lineno 3092</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="destroy"><span class="type-signature"></span>destroy<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Destroy this endpoint.  Cleans up everything and disconnects any and all connections</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3266">lineno 3266</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="disconnect"><span class="type-signature"></span>disconnect<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Disconnect the endpoint from a remote endpoint.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3118">lineno 3118</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getLocalEndpointID"><span class="type-signature"></span>getLocalEndpointID<span class="signature">()</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>Local EndpointID this endpoint is using.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3259">lineno 3259</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getRemoteEndpointID"><span class="type-signature"></span>getRemoteEndpointID<span class="signature">()</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>Remote EndpointID this endpoint is connected to.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3252">lineno 3252</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getUserID"><span class="type-signature"></span>getUserID<span class="signature">()</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return user id</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3213">lineno 3213</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Local UserID that endpoint is using</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="ready"><span class="type-signature"></span>ready<span class="signature">()</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>Endpoint is ready to connect</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3229">lineno 3229</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="reject"><span class="type-signature"></span>reject<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Reject an inbound request.  This is typically called after a
<a href="module-rtcomm.RtcommEndpoint.html#event:session:alerting"><code>session:alerting</code></a> event</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3172">lineno 3172</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="sessionStarted"><span class="type-signature"></span>sessionStarted<span class="signature">()</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>The Signaling Session is started</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3237">lineno 3237</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="sessionStopped"><span class="type-signature"></span>sessionStopped<span class="signature">()</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>The Signaling Session does not exist or is stopped</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3244">lineno 3244</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">boolean</span>
</dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Type Definitions</h3>
<dl>
<dt>
<h4 class="name" id="config">config</h4>
</dt>
<dd>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">object</span>
</li>
</ul>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Argument</th>
<th>Default</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>autoEnable</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
false
</td>
<td class="description last"><p>Automatically enable webrtc/chat upon connect if feature is supported (webrtc/chat = true);</p></td>
</tr>
<tr>
<td class="name"><code>userid</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
null
</td>
<td class="description last"><p>UserID the endpoint will use (generally provided by the EndpointProvider</p></td>
</tr>
<tr>
<td class="name"><code>appContext</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
null
</td>
<td class="description last"><p>UI Component to attach outbound media stream</p></td>
</tr>
<tr>
<td class="name"><code>ringtone</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
null
</td>
<td class="description last"><p>Path to a  ringtone to play when we are ringing on inbound call</p></td>
</tr>
<tr>
<td class="name"><code>ringbacktone</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
null
</td>
<td class="description last"><p>path to a ringbacktone to play on outbound call</p></td>
</tr>
<tr>
<td class="name"><code>webrtc</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
true
</td>
<td class="description last"><p>Whether the endpoint supports webrtc</p></td>
</tr>
<tr>
<td class="name"><code>webrtcConfig</code></td>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.WebRTCConnection.html#webrtcConfig">module:rtcomm.RtcommEndpoint.WebRTCConnection~webrtcConfig</a></span>
</td>
<td class="attributes">
</td>
<td class="default">
</td>
<td class="description last"><p>Object to configure webrtc with (rather than on enable)</p></td>
</tr>
<tr>
<td class="name"><code>chat</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
true
</td>
<td class="description last"><p>Wehther the endpoint supports chat</p></td>
</tr>
<tr>
<td class="name"><code>chatConfig</code></td>
<td class="type">
<span class="param-type">module:rtcomm.RtcommEndpoint.WebRTCConnection~chatConfig</span>
</td>
<td class="attributes">
</td>
<td class="default">
</td>
<td class="description last"><p>object to pre-configure chat with (rather than on enable)</p></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2632">lineno 2632</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="Event">Event</h4>
</dt>
<dd>
<div class="description">
<p>RtcommEndpoint Event type</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">Object</span>
</li>
</ul>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Argument</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>eventName</code></td>
<td class="type">
<span class="param-type">name</span>
</td>
<td class="attributes">
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>endpointObject</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>an object passed with the event</p></td>
</tr>
<tr>
<td class="name"><code>reason</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Used for failure messages</p></td>
</tr>
<tr>
<td class="name"><code>protocols</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Used for alerting messages</p></td>
</tr>
<tr>
<td class="name"><code>message</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Used for chat:message and session:alerting</p></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2723">lineno 2723</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Events</h3>
<dl>
<dt>
<h4 class="name" id="event:chat:connected">chat:connected</h4>
</dt>
<dd>
<div class="description">
<p>A chat session to a  peer has been established</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2823">lineno 2823</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:chat:disconnected">chat:disconnected</h4>
</dt>
<dd>
<div class="description">
<p>The connection to a peer has been closed</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2829">lineno 2829</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:chat:message">chat:message</h4>
</dt>
<dd>
<div class="description">
<p>A message has arrived from a peer</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2817">lineno 2817</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:destroyed">destroyed</h4>
</dt>
<dd>
<div class="description">
<p>The endpoint has destroyed itself, clean it up.</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html">module:rtcomm.RtcommEndpoint</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2835">lineno 2835</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:onetimemessage">onetimemessage</h4>
</dt>
<dd>
<div class="description">
<p>The endpoint received a 'onetimemessage'. The content of the message
should be in the 'otm' header</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html">module:rtcomm.RtcommEndpoint</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2841">lineno 2841</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:session:alerting">session:alerting</h4>
</dt>
<dd>
<div class="description">
<p>An inbound connection is being requested.</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2768">lineno 2768</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:session:failed">session:failed</h4>
</dt>
<dd>
<div class="description">
<p>A failure occurred establishing the session (check reason)</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2774">lineno 2774</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:session:queued">session:queued</h4>
</dt>
<dd>
<div class="description">
<p>A Queue has been contacted and we are waiting for a response.</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2756">lineno 2756</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:session:refer">session:refer</h4>
</dt>
<dd>
<div class="description">
<p>An inbound request to establish a call via
3PCC was initiated</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2741">lineno 2741</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:session:ringing">session:ringing</h4>
</dt>
<dd>
<div class="description">
<p>A peer has been reached, but not connected (inbound/outound)</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2750">lineno 2750</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:session:ringing">session:ringing</h4>
</dt>
<dd>
<div class="description">
<p>A peer has been reached, but not connected (inbound/outound)</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2762">lineno 2762</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:session:started">session:started</h4>
</dt>
<dd>
<div class="description">
<p>A signaling session to a peer has been established</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2735">lineno 2735</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:session:stopped">session:stopped</h4>
</dt>
<dd>
<div class="description">
<p>The session has stopped</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2780">lineno 2780</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:webrtc:connected">webrtc:connected</h4>
</dt>
<dd>
<div class="description">
<p>A PeerConnection to a peer has been established</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2787">lineno 2787</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:webrtc:disconnected">webrtc:disconnected</h4>
</dt>
<dd>
<div class="description">
<p>The connection to a peer has been closed</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2793">lineno 2793</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:webrtc:failed">webrtc:failed</h4>
</dt>
<dd>
<div class="description">
<p>Creating the connection to a peer failed</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2811">lineno 2811</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:webrtc:remotemuted">webrtc:remotemuted</h4>
</dt>
<dd>
<div class="description">
<p>The remote peer muted their stream</p>
</div>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>Additional</code></td>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"><p>properties of the Event Object:
label: label of the stream
audio: boolean indicating muted(false) or not(true)
video: boolean indicating muted(false) or not(true)</p></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2800">lineno 2800</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>