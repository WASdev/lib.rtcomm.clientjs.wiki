<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: RtcommEndpoint</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="module-rtcomm.API.md">rtcomm</a>.</span>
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
<p>This object can only be created with the <a href="module-rtcomm.EndpointProvider.API.md#getRtcommEndpoint"><code>getRtcommEndpoint</code></a> function.
</p><p>
The RtcommEndpoint object provides an interface for the UI Developer to attach
Video and Audio input/output.  Essentially mapping a broadcast stream(a MediaStream that
is intended to be sent) to a RTCPeerConnection output stream.   When an inbound stream
is added to a RTCPeerConnection, then this also informs the RTCPeerConnection
where to send that stream in the User Interface.
</p><p>
See the example under <a href="module-rtcomm.EndpointProvider.API.md#getRtcommEndpoint"><code>getRtcommEndpoint</code></a></p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3787">lineno 3787</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Extends</h3>
<ul>
<li><a href="module-rtcomm.util.RtcommBaseObject.API.md">module:rtcomm.util.RtcommBaseObject</a></li>
</ul>
<h3 class="subsection-title">Classes</h3>
<dl>
<dt><a href="module-rtcomm.RtcommEndpoint.Chat.API.md">Chat</a></dt>
<dd></dd>
<dt><a href="module-rtcomm.RtcommEndpoint.WebRTCConnection.API.md">WebRTCConnection</a></dt>
<dd></dd>
</dl>
<h3 class="subsection-title">Members</h3>
<dl>
<dt>
<h4 class="name" id="chat"><span class="type-signature">&lt;readonly> </span>chat<span class="type-signature"> :<a href="module-rtcomm.RtcommEndpoint.Chat.API.md">module:rtcomm.RtcommEndpoint.Chat</a></span></h4>
</dt>
<dd>
<div class="description">
<p>The attached <a href="module-rtcomm.RtcommEndpoint.Chat.API.md"><code>module:rtcomm.RtcommEndpoint.Chat</code></a> object
if enabled null if not enabled</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.Chat.API.md">module:rtcomm.RtcommEndpoint.Chat</a></span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3841">lineno 3841</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="webrtc"><span class="type-signature">&lt;readonly> </span>webrtc<span class="type-signature"> :<a href="module-rtcomm.RtcommEndpoint.WebRTCConnection.API.md">module:rtcomm.RtcommEndpoint.WebRTCConnection</a></span></h4>
</dt>
<dd>
<div class="description">
<p>The attached <a href="module-rtcomm.RtcommEndpoint.WebRTCConnection.API.md"><code>module:rtcomm.RtcommEndpoint.WebRTCConnection</code></a> object
if enabled null if not enabled</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.WebRTCConnection.API.md">module:rtcomm.RtcommEndpoint.WebRTCConnection</a></span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3833">lineno 3833</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="accept"><span class="type-signature"></span>accept<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Accept an inbound request.  This is typically called after a
<a href="module-rtcomm.RtcommEndpoint.API.md#event:session:alerting"><code>session:alerting</code></a> event</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L4163">lineno 4163</a>
</li>
</ul></dd>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L4102">lineno 4102</a>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L4248">lineno 4248</a>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L4147">lineno 4147</a>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L4241">lineno 4241</a>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L4234">lineno 4234</a>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L4200">lineno 4200</a>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L4211">lineno 4211</a>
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
<a href="module-rtcomm.RtcommEndpoint.API.md#event:session:alerting"><code>session:alerting</code></a> event</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L4182">lineno 4182</a>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L4219">lineno 4219</a>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L4226">lineno 4226</a>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3845">lineno 3845</a>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.API.md#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3928">lineno 3928</a>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.API.md#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3934">lineno 3934</a>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.API.md#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3922">lineno 3922</a>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.API.md">module:rtcomm.RtcommEndpoint</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3940">lineno 3940</a>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.API.md#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3878">lineno 3878</a>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.API.md#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3884">lineno 3884</a>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.API.md#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3863">lineno 3863</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:session:rejected">session:rejected</h4>
</dt>
<dd>
<div class="description">
<p>The remote party rejected establishing the session</p>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.API.md#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3890">lineno 3890</a>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.API.md#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3872">lineno 3872</a>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.API.md#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3857">lineno 3857</a>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.API.md#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3896">lineno 3896</a>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.API.md#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3903">lineno 3903</a>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.API.md#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3909">lineno 3909</a>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.API.md#Event">module:rtcomm.RtcommEndpoint~Event</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3916">lineno 3916</a>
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
