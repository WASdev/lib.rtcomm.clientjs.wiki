<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: EndpointProvider</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="module-rtcomm.html">rtcomm</a>.</span>
EndpointProvider
</h2>
<div class="class-description"><p>Provides Services to register a user and create RtcommEndpoints</p>
<p></p><p>
This programming interface lets a JavaScript client application use a <a href="module-rtcomm.RtcommEndpoint.html"><code>Real Time Communication Endpoint</code></a>
to implement WebRTC simply. When <a href="module-rtcomm.EndpointProvider.html"><code>instantiated</code></a> &amp; <code>initialized</code> the
EndpointProvider connects to the defined MQTT Server and subscribes to a unique topic that is used to receive inbound communication.</p>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2393">lineno 2393</a>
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
<h4 class="name" id="config"><span class="type-signature"></span>config<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Store the configuration for the object, provided during the init()</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2407">lineno 2407</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getLogLevel"><span class="type-signature"></span>getLogLevel<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Return  LogLevel</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2873">lineno 2873</a>
</li>
</ul></dd>
</dl>
</dd>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2422">lineno 2422</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="setLogLevel"><span class="type-signature"></span>setLogLevel<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Set LogLevel</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2869">lineno 2869</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="endpoints"><span class="type-signature"></span>endpoints<span class="signature">()</span><span class="type-signature"> &rarr; {Array}</span></h4>
</dt>
<dd>
<div class="description">
<p>available endpoints</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2877">lineno 2877</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Array of Endpoint Objects</p>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2849">lineno 2849</a>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2730">lineno 2730</a>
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
<h4 class="name" id="getRtcommEndpoint"><span class="type-signature"></span>getRtcommEndpoint<span class="signature">(<span class="optional">config</span>)</span><span class="type-signature"> &rarr; {<a href="module-rtcomm.RtcommEndpoint.html">module:rtcomm.RtcommEndpoint</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>getRtcommEndpoint
Factory method that returns a RtcommEndpoint object to be used by a UI component.</p>
<p> The RtcommEndpoint object provides an interface for the UI Developer to attach Video and Audio input/output.
Essentially mapping a broadcast stream(a MediaStream that is intended to be sent) to a RTCPeerConnection output
stream.   When an inbound stream is added to a RTCPeerConnection, then the RtcommEndpoint object also informs the
RTCPeerConnection where to send that stream in the User Interface.</p>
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
<td class="name"><code>audio</code></td>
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
<td class="name"><code>video</code></td>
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
<td class="name"><code>data</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
true
</td>
<td class="description last"><p>Support data in the PeerConnection - defaults to true</p></td>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2690">lineno 2690</a>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html">module:rtcomm.RtcommEndpoint</a></span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code> var endpointProvider = new rtcomm.EndpointProvider();
var endpointConfig = {
audio: true,
video: true,
data: false,
autoAnswer: false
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2858">lineno 2858</a>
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
<p>A Session Queue is a subscription to a Shared Topic.  By joining a queue, it enables
the all RtcommEndpoints to be 'available' to receive an inbound request from the queue topic.
Generally, this could be used for an Agent scenario where many endpoints have joined the
queue, but only 1 endpoint will receive the inbound request.</p>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2805">lineno 2805</a>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2827">lineno 2827</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="setAppContext"><span class="type-signature"></span>setAppContext<span class="signature">()</span><span class="type-signature"> &rarr; {<a href="module-rtcomm.EndpointProvider.html">module:rtcomm.EndpointProvider</a>}</span></h4>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2753">lineno 2753</a>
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
<span class="param-type"><a href="module-rtcomm.EndpointProvider.html">module:rtcomm.EndpointProvider</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="start"><span class="type-signature"></span>start<span class="signature">(config, <span class="optional">onSuccess</span>, <span class="optional">onFailure</span>)</span><span class="type-signature"> &rarr; {<a href="module-rtcomm.EndpointProvider.html">module:rtcomm.EndpointProvider</a>}</span></h4>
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
<td class="name"><code>rtcommTopicName</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
management
</td>
<td class="description last"><p>rtcommTopicName on rtcomm server</p></td>
</tr>
<tr>
<td class="name"><code>topicPath</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
/rtcomm/
</td>
<td class="description last"><p>MQTT Path to prefix rtcommTopicName with and register under</p></td>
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
<td class="description last"><p>Automatically create a <a href="module-rtcomm.RtcommEndpoint.html"><code>RtcommEndpoint</code></a></p></td>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2486">lineno 2486</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-rtcomm.EndpointProvider.html">module:rtcomm.EndpointProvider</a></span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>var endpointProvider = new ibm.rtcomm.RtcommEndpointProvider();
var endpointProviderConfig = {
server : 'broker.mqttdashboard.com',
userid : 'ibmAgent1@mysurance.org',
topicPath : '/rtcomm/',
port : 8000,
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
<p>populate the session queues</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2783">lineno 2783</a>
</li>
</ul></dd>
</dl>
<h5>Fires:</h5>
<ul>
<li><a href="module-rtcomm.EndpointProvider.html#event:queueupdate">module:rtcomm.EndpointProvider#event:queueupdate</a></li>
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
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html">module:rtcomm.RtcommEndpoint</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2425">lineno 2425</a>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L2431">lineno 2431</a>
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