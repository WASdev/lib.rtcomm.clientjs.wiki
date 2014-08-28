<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: EndpointProvider</h1>
<section>
<header>
<h2>
EndpointProvider
</h2>
<div class="class-description"><p>Provides Services to register a user and create RtcommEndpoints</p>
<p></p><p>
This programming interface lets a JavaScript client application use a <a href="module-rtcomm.RtcommEndpoint.html"><code>Real Time Communication Endpoint</code></a>
to implement WebRTC simply. When <a href="module-rtcomm.EndpointProvider.html"><code>instantiated</code></a> &amp; <code>initialized</code> the
RtcommEndpointProvider connects to the defined MQTT Server and subscribes to a unique topic that is used to receive inbound communication.   </p>
<p></p><p>
See the example in <a href="module-rtcomm.EndpointProvider.html#init"><code>EndpointProvider.init()</code></a></p>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js">EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js#L32">lineno 32</a>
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
<h4 class="name" id="services"><span class="type-signature"></span>services<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>services supported by the EndpointConnection, populated in init()</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js">EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js#L69">lineno 69</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="createRtcommEndpoint"><span class="type-signature"></span>createRtcommEndpoint<span class="signature">(endpointConfig)</span><span class="type-signature"> &rarr; {<a href="module-rtcomm.RtcommEndpoint.html">module:rtcomm.RtcommEndpoint</a>|RtcommEndpoint}</span></h4>
</dt>
<dd>
<div class="description">
<p>createRtcommEndpoint - Factory method that returns a RtcommEndpoint object to be used
by a UI component.  </p>
<p> The rtcommEndpoint object provides an interface for the UI Developer to attach Video and Audio input/output.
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
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>endpointConfig</code></td>
<td class="type">
<span class="param-type"><a href="module-rtcomm.EndpointProvider.html#EndpointConfig">module:rtcomm.EndpointProvider~EndpointConfig</a></span>
</td>
<td class="description last"><p>Configuration to initialize endpoint with.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js">EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js#L275">lineno 275</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<div class="param-desc">
Error
</div>
<h5>Returns:</h5>
<div class="param-desc">
<p>A RtcommEndpoint Object</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.html">module:rtcomm.RtcommEndpoint</a></span>
|
<span class="param-type">RtcommEndpoint</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>
var endpointConfig = {
audio: true,
video: true,
data: false,
};
rtcommEndpointProvider.createRtcommEndpoint(endpointConfig);
</code></pre>
</dd>
<dt>
<h4 class="name" id="init"><span class="type-signature"></span>init<span class="signature">(config, <span class="optional">onSuccess</span>, <span class="optional">onFailure</span>, <span class="optional">status</span>)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>init method
This method is required to be called prior to doing anything else.</p>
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
<span class="param-type"><a href="module-rtcomm.EndpointProvider.html#InitOptions">module:rtcomm.EndpointProvider~InitOptions</a></span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>Configuration object for init</p></td>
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
<tr>
<td class="name"><code>status</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Callback function to monitor status of init</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js">EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js#L117">lineno 117</a>
</li>
</ul></dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>var endpointProvider = new ibm.rtcomm.RtcommEndpointProvider();
var endpointProviderConfig = {
server : 'broker.mqttdashboard.com',
userid : 'ibmAgent1@mysurance.org',
connectorTopicName : 'endpointConnector',
connectorTopicPath : '/rtcomm/',
port : 8000,
register: true,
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
<h4 class="name" id="lookup"><span class="type-signature"></span>lookup<span class="signature">(userid, cbSuccess, cbFailure)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Query registry for a user</p>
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
<td class="name"><code>userid</code></td>
<td class="type">
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>cbSuccess</code></td>
<td class="type">
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>cbFailure</code></td>
<td class="type">
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js">EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js#L358">lineno 358</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="register"><span class="type-signature"></span>register<span class="signature">(<span class="optional">onSuccess</span>, <span class="optional">onFailure</span>)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Register the 'userid' used in <code>init</code> with the
rtcomm service so it can be looked up and receive
inbound requests.</p>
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
<td class="name"><code>onSuccess</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Called when lookup completes successfully with the returned message about the userid</p></td>
</tr>
<tr>
<td class="name"><code>onFailure</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Callback executed if lookup fails, argument contains reason.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js">EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js#L323">lineno 323</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="unregister"><span class="type-signature"></span>unregister<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Unregister from the server</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js">EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js#L346">lineno 346</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Type Definitions</h3>
<dl>
<dt>
<h4 class="name" id="EndpointConfig">EndpointConfig</h4>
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
<td class="description last"><p>Support data in the PeerConnectio - defaults to true</p></td>
</tr>
<tr>
<td class="name"><code>context</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
'none'
</td>
<td class="description last"><p>Context for the Handler. Used in messages and with the server. defaults to 'none'</p></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js">EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js#L244">lineno 244</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="InitOptions">InitOptions</h4>
</dt>
<dd>
<div class="description">
<p>EndpointProvider Init config object</p>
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
<td class="name"><code>userid</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
</td>
<td class="default">
</td>
<td class="description last"><p>User ID or Identity</p></td>
</tr>
<tr>
<td class="name"><code>connectorTopicName</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
endpointConnection
</td>
<td class="description last"><p>connectorTopicName on rtcomm server</p></td>
</tr>
<tr>
<td class="name"><code>connectorTopicPath</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
/rtcomm/
</td>
<td class="description last"><p>MQTT Path to prefix connectorTopicName with and register under</p></td>
</tr>
<tr>
<td class="name"><code>register</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
false
</td>
<td class="description last"><p>Automatically register</p></td>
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
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js">EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js#L71">lineno 71</a>
</li>
</ul></dd>
</dl>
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
<span class="param-type">module:rtcomm#RtcommEndpoint</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js">EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/EndpointProvider.js#L61">lineno 61</a>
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