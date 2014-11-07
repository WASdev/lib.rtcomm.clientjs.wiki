<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: EndpointProvider</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="module-rtcomm.API.md">rtcomm</a>.</span>
EndpointProvider
</h2>
<div class="class-description"><p>Provides Services to register a user and create Endpoints (RtcommEndpoints &amp; MqttEndpoints)</p>
<p></p><p>
This programming interface lets a JavaScript client application use
a <a href="module-rtcomm.RtcommEndpoint.API.md"><code>Real Time Communication Endpoint</code></a>
to implement WebRTC simply. When <a href="module-rtcomm.EndpointProvider.API.md"><code>instantiated</code></a>
&amp; <code>initialized</code> the
EndpointProvider connects to the defined MQTT Server and subscribes to a unique topic
that is used to receive inbound communication.</p>
<p></p><p>
See the example in <code>EndpointProvider.init()</code></p>
<p></p></div>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="EndpointProvider"><span class="type-signature"></span>new EndpointProvider<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L2635">lineno 2635</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Requires</h3>
<ul>
<li><code>mqttws31.js</code></li>
</ul>
<h3 class="subsection-title">Members</h3>
<dl>
<dt>
<h4 class="name" id="ready"><span class="type-signature"></span>ready<span class="type-signature"> :boolean</span></h4>
</dt>
<dd>
<div class="description">
<p>State of the EndpointProvider</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">boolean</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L2665">lineno 2665</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="currentState"><span class="type-signature"></span>currentState<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Return object indicating state of EndpointProvider
<em>NOTE</em> Generally used for debugging purposes</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3203">lineno 3203</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="destroy"><span class="type-signature"></span>destroy<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Destroy all endpoints and cleanup the endpointProvider.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3032">lineno 3032</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="endpoints"><span class="type-signature"></span>endpoints<span class="signature">()</span><span class="type-signature"> &rarr; {Array}</span></h4>
</dt>
<dd>
<div class="description">
<p>Array of <a href="module-rtcomm.RtcommEndpoint.API.md"><code>RtcommEndpoint</code></a> objects that
are associated with this  EndpointProvider</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3197">lineno 3197</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Array of <a href="module-rtcomm.RtcommEndpoint.API.md"><code>RtcommEndpoint</code></a></p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getAllQueues"><span class="type-signature"></span>getAllQueues<span class="signature">()</span><span class="type-signature"> &rarr; {object}</span></h4>
</dt>
<dd>
<div class="description">
<p>List Available Session Queues</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3164">lineno 3164</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Object keyed on QueueID. The value is a Queue Object
that can be used to determine is the queue is active or not.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">object</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getEndpointConnection"><span class="type-signature"></span>getEndpointConnection<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Return the endpointConnection the EndpointProvider is using</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3177">lineno 3177</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getLogLevel"><span class="type-signature"></span>getLogLevel<span class="signature">()</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return  LogLevel</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3191">lineno 3191</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>INFO, MESSAGE, DEBUG, TRACE</p>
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
<h4 class="name" id="getMqttEndpoint"><span class="type-signature"></span>getMqttEndpoint<span class="signature">()</span><span class="type-signature"> &rarr; {module:rtcomm.MqttEndpoint}</span></h4>
</dt>
<dd>
<div class="description">
<p>Create Mqtt Endpoint</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3025">lineno 3025</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">module:rtcomm.MqttEndpoint</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getRtcommEndpoint"><span class="type-signature"></span>getRtcommEndpoint<span class="signature">(<span class="optional">config</span>)</span><span class="type-signature"> &rarr; {<a href="module-rtcomm.RtcommEndpoint.API.md">module:rtcomm.RtcommEndpoint</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Factory method that returns a RtcommEndpoint object to be used by a UI component.
</p><p>
The RtcommEndpoint object provides an interface for the UI Developer to attach
Video and Audio input/output. Essentially mapping a broadcast stream(a MediaStream
that is intended to be sent) to a RTCPeerConnection output stream.   When an inbound
stream is added to a RTCPeerConnection, then the RtcommEndpoint object also informs the
RTCPeerConnection where to send that stream in the User Interface.
</p><p></p>
</div>
<h5>Parameters:</h5>
<table class="params">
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
<td class="name"><code>config</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last">
<h6>Properties</h6>
<table class="params">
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
<td class="description last"><p>Support audio in the PeerConnection - defaults to true</p></td>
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
<td class="description last"><p>Support video in the PeerConnection - defaults to true</p></td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L2958">lineno 2958</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<div class="param-desc">
Error
</div>
<h5>Returns:</h5>
<div class="param-desc">
<p>RtcommEndpoint</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.API.md">module:rtcomm.RtcommEndpoint</a></span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code> var endpointProvider = new rtcomm.EndpointProvider();
var endpointConfig = {
chat: true,
webrtc: true,
};
endpointProvider.getRtcommEndpoint(endpointConfig);</code></pre>
</dd>
<dt>
<h4 class="name" id="getUserID"><span class="type-signature"></span>getUserID<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Return the userID the EndpointProvider is using</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3173">lineno 3173</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="joinQueue"><span class="type-signature"></span>joinQueue<span class="signature">(queueid)</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>Join a Session Queue</p>
<p>
A Session Queue is a subscription to a Shared Topic.  By joining a queue, it enables
the all RtcommEndpoints to be 'available' to receive an inbound request from the queue topic.
Generally, this could be used for an Agent scenario where many endpoints have joined the
queue, but only 1 endpoint will receive the inbound request.<br></p>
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
<td class="name"><code>queueid</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Id of a queue to join.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3109">lineno 3109</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<dl>
<dt>
<div class="param-desc">
Unable to find Queue specified
</div>
</dt>
<dt>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Error</span>
</dd>
</dl>
</dt>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Queue Join successful</p>
</div>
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
<h4 class="name" id="leaveAllQueues"><span class="type-signature"></span>leaveAllQueues<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Leave all queues currently joined</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3151">lineno 3151</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="leaveQueue"><span class="type-signature"></span>leaveQueue<span class="signature">(queueid)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Leave a queue</p>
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
<td class="name"><code>queueid</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Id of a queue to leave.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3131">lineno 3131</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="setAppContext"><span class="type-signature"></span>setAppContext<span class="signature">()</span><span class="type-signature"> &rarr; {<a href="module-rtcomm.EndpointProvider.API.md">module:rtcomm.EndpointProvider</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Set the AppContext. </p>
<p>It is necessary to call setAppContext() prior to getRtcommEndpoint() if
init() has not been called</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3055">lineno 3055</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<dl>
<dt>
<div class="param-desc">
Cannot change appContext once init'd
</div>
</dt>
<dt>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Error</span>
</dd>
</dl>
</dt>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>EndpointProvider object</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-rtcomm.EndpointProvider.API.md">module:rtcomm.EndpointProvider</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="setLogLevel"><span class="type-signature"></span>setLogLevel<span class="signature">(INFO,)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Set LogLevel</p>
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
<td class="name"><code>INFO,</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>MESSAGE, DEBUG, TRACE</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3185">lineno 3185</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="setRtcommEndpointConfig"><span class="type-signature"></span>setRtcommEndpointConfig<span class="signature">(<span class="optional">config</span>)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Pre-define RtcommEndpoint configuration.  This provides the means to create a common
configuration all RtcommEndpoints will use, including the same event handlers.  </p>
<p><em>NOTE</em> This should be set PRIOR to calling getRtcommEndpoint()</p>
</div>
<h5>Parameters:</h5>
<table class="params">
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
<td class="name"><code>config</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last">
<h6>Properties</h6>
<table class="params">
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
<td class="description last"><p>Support audio in the PeerConnection - defaults to true</p></td>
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
<td class="description last"><p>Support video in the PeerConnection - defaults to true</p></td>
</tr>
<tr>
<td class="name"><code>broadcast</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
</td>
<td class="description last">
<h6>Properties</h6>
<table class="params">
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
<td class="name"><code>audio</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Endpoint should broadcast Audio</p></td>
</tr>
<tr>
<td class="name"><code>video</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Endpoint should broadcast Video</p></td>
</tr>
</tbody>
</table>
</td>
</tr>
<tr>
<td class="name"><code>event</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
</td>
<td class="description last"><p>Events are defined in <a href="module-rtcomm.RtcommEndpoint.API.md"><code>RtcommEndpoint</code></a></p></td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L2929">lineno 2929</a>
</li>
</ul></dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>endpointProvider.setRtcommEndpointConfig({
webrtc: true,
chat: true,
broadcast: { audio: true, video: true},
'session:started': function(event) {
},
'session:alerting': function(event) {
}
});</code></pre>
</dd>
<dt>
<h4 class="name" id="start"><span class="type-signature"></span>start<span class="signature">(config, <span class="optional">onSuccess</span>, <span class="optional">onFailure</span>)</span><span class="type-signature"> &rarr; {<a href="module-rtcomm.EndpointProvider.API.md">module:rtcomm.EndpointProvider</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>init method</p>
<p> This method is required to be called prior to doing anything else.  If init() is called w/ a userid, the
userid is <em>automatically</em> registered.  If it is called w/out a userid, then the EndpointProvider is
<em>anonymous</em>.  A userid will be generated for security purposes called 'GUEST-<randomnumber>'.  This is
necessary to have a localEndpointID that can be used for MQTT security.</randomnumber></p>
</div>
<h5>Parameters:</h5>
<table class="params">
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
<td class="name"><code>config</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="attributes">
</td>
<td class="description last">
<h6>Properties</h6>
<table class="params">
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
<td class="name"><code>server</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
</td>
<td class="default">
</td>
<td class="description last"><p>MQTT Server</p></td>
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
</td>
<td class="description last"><p>User ID or Identity</p></td>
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
rtcomm
</td>
<td class="description last"><p>App Context for EndpointProvider</p></td>
</tr>
<tr>
<td class="name"><code>port</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
1883
</td>
<td class="description last"><p>MQTT Server Port</p></td>
</tr>
<tr>
<td class="name"><code>managementTopicName</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
management
</td>
<td class="description last"><p>managementTopicName on rtcomm server</p></td>
</tr>
<tr>
<td class="name"><code>rtcommTopicPath</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
/rtcomm/
</td>
<td class="description last"><p>MQTT Path to prefix managementTopicName with and register under</p></td>
</tr>
<tr>
<td class="name"><code>createEndpoint</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
false
</td>
<td class="description last"><p>Automatically create a <a href="module-rtcomm.RtcommEndpoint.API.md"><code>RtcommEndpoint</code></a></p></td>
</tr>
</tbody>
</table>
</td>
</tr>
<tr>
<td class="name"><code>onSuccess</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Callback function when init is complete successfully.</p></td>
</tr>
<tr>
<td class="name"><code>onFailure</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Callback funtion if a failure occurs during init</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L2730">lineno 2730</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-rtcomm.EndpointProvider.API.md">module:rtcomm.EndpointProvider</a></span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>var endpointProvider = new ibm.rtcomm.RtcommEndpointProvider();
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
);</code></pre>
</dd>
<dt>
<h4 class="name" id="updateQueues"><span class="type-signature"></span>updateQueues<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Update queues from server</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L3086">lineno 3086</a>
</li>
</ul></dd>
</dl>
<h5>Fires:</h5>
<ul>
<li><a href="module-rtcomm.EndpointProvider.API.md#event:queueupdate">module:rtcomm.EndpointProvider#event:queueupdate</a></li>
</ul>
</dd>
</dl>
<h3 class="subsection-title">Events</h3>
<dl>
<dt>
<h4 class="name" id="event:newendpoint">newendpoint</h4>
</dt>
<dd>
<div class="description">
<p>A new RtcommEndpoint was created from an inbound</p>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L2668">lineno 2668</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:queueupdate">queueupdate</h4>
</dt>
<dd>
<div class="description">
<p>The Session Queue was updated from the server</p>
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
<span class="param-type">module:rtcomm.Queues</span>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-beta.7/rtcomm.js#L2674">lineno 2674</a>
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
