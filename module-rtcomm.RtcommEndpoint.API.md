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
The RtcommEndpoint object provides an interface for the UI Developer to attach Video and Audio input/output.
Essentially mapping a broadcast stream(a MediaStream that is intended to be sent) to a RTCPeerConnection output
stream.   When an inbound stream is added to a RTCPeerConnection, then this also informs the RTCPeerConnection
where to send that stream in the User Interface.
</p><p>
See the example under <a href="module-rtcomm.EndpointProvider.html#getRtcommEndpoint"><code>getRtcommEndpoint</code></a></p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3295">lineno 3295</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Extends</h3>
<ul>
<li><a href="module-rtcomm.util.RtcommBaseObject.html">module:rtcomm.util.RtcommBaseObject</a></li>
</ul>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="acceptEndpoint"><span class="type-signature"></span>acceptEndpoint<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Answers a call - [Sends an 'answer' on a connection that is inbound]</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3679">lineno 3679</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<div class="param-desc">
Error Could not find connection to answer
</div>
</dd>
<dt>
<h4 class="name" id="addEndpoint"><span class="type-signature"></span>addEndpoint<span class="signature">(remoteId)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Create a connection and send an offer to the id passed</p>
<p></p><p>
This will go through event state &quot;trying&quot; --&gt; &quot;ringing&quot; --&gt; &quot;connected&quot;,
These should be handled through onEvent</p>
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
<td class="name"><code>remoteId</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Id of CALLEE.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3653">lineno 3653</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<div class="param-desc">
Error No ID passed
</div>
</dd>
<dt>
<h4 class="name" id="attachLocalMedia"><span class="type-signature"></span>attachLocalMedia<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>attachLocalMedia method used to validate internal setup and set things up if not already done.</p>
<p>The setup requires a mediaOut &amp; mediaIn object w/ src attribute.  it also requires a localStream, or it will add it.
We should decouple this...</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3598">lineno 3598</a>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3509">lineno 3509</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="disconnect"><span class="type-signature"></span>disconnect<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Destroys an existing connection. If there are more than one, then requires an ID</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3714">lineno 3714</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<div class="param-desc">
Error Could not find connection to hangup
</div>
</dd>
<dt>
<h4 class="name" id="getAppContext"><span class="type-signature"></span>getAppContext<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>context of the endpoint instance.  This is used to match nodes on endpoints so that each endpoint
should have a node with the same context in order to communicate with each other. There can
only be one context + audio/video/data combination.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3802">lineno 3802</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<div class="param-desc">
Error Context already exists
</div>
<h5>Example</h5>
<pre class="prettyprint"><code> // get the context
var context = rtcommEndpoint.getAppContext();
// set the context
rtcommEndpoint.setAppContext("newcontext");
</code></pre>
</dd>
<dt>
<h4 class="name" id="getAudio"><span class="type-signature"></span>getAudio<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Whether audio is enabled or not in the RtcommEndpoint.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3770">lineno 3770</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<div class="param-desc">
Error Resulting Audio/Video/Data combination already exists for the context.
</div>
</dd>
<dt>
<h4 class="name" id="getData"><span class="type-signature"></span>getData<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Whether data is enabled or not in the RtcommEndpoint.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3786">lineno 3786</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<div class="param-desc">
Error Resulting Audio/Video/Data combination already exists for the context.
</div>
</dd>
<dt>
<h4 class="name" id="getMediaIn"><span class="type-signature"></span>getMediaIn<span class="signature">(value)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>DOM node to link the RtcommEndpoint inbound media stream to.</p>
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
<td class="name"><code>value</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>DOM Endpoint with 'src' attribute like a 'video' node.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3829">lineno 3829</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<div class="param-desc">
Error Object does not have a src attribute
</div>
</dd>
<dt>
<h4 class="name" id="getMediaOut"><span class="type-signature"></span>getMediaOut<span class="signature">(value)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>DOM Endpoint to link outbound media stream to.</p>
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
<td class="name"><code>value</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>DOM Endpoint with 'src' attribute like a 'video' node.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3849">lineno 3849</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<div class="param-desc">
Error Object does not have a src attribute
</div>
</dd>
<dt>
<h4 class="name" id="getUserID"><span class="type-signature"></span>getUserID<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Return userid associated with this RtcommEndpoint</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3807">lineno 3807</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getVideo"><span class="type-signature"></span>getVideo<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Whether Video is enabled or not in the RtcommEndpoint.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3778">lineno 3778</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<div class="param-desc">
Error Resulting Audio/Video/Data combination already exists for the context.
</div>
</dd>
<dt>
<h4 class="name" id="init"><span class="type-signature"></span>init<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>initialize the object</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3464">lineno 3464</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="isReady"><span class="type-signature"></span>isReady<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>RtcommEndpoint is ready to initiate a connection</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3811">lineno 3811</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="rejectEndpoint"><span class="type-signature"></span>rejectEndpoint<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>reject an incoming request.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3699">lineno 3699</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="setEndpointConnection"><span class="type-signature"></span>setEndpointConnection<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>set the endpointConnection IFF it is null</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3745">lineno 3745</a>
</li>
</ul></dd>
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
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>name</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>name of event</p></td>
</tr>
<tr>
<td class="name"><code>message</code></td>
<td class="type">
<span class="param-type">message</span>
</td>
<td class="description last"><p>a message associated with the event</p></td>
</tr>
<tr>
<td class="name"><code>object</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last"><p>an object passed with the event</p></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3326">lineno 3326</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Events</h3>
<dl>
<dt>
<h4 class="name" id="event:connected">connected</h4>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3335">lineno 3335</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:connected">connected</h4>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3341">lineno 3341</a>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3382">lineno 3382</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:disconnected">disconnected</h4>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3352">lineno 3352</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:failed">failed</h4>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3388">lineno 3388</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:incoming">incoming</h4>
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
<span class="param-type">module:rtcomm.WebRTCConnection</span>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3370">lineno 3370</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:message">message</h4>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3376">lineno 3376</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:ringing">ringing</h4>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3358">lineno 3358</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="event:trying">trying</h4>
</dt>
<dd>
<div class="description">
<p>A connection is being attempted (outbound only)</p>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js">rtcomm.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/release-v1.0.0-beta.5/rtcomm.js#L3364">lineno 3364</a>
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