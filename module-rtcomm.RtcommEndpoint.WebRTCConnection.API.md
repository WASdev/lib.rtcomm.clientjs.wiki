<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: WebRTCConnection</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="module-rtcomm.html">rtcomm</a><a href="module-rtcomm.RtcommEndpoint.html">.RtcommEndpoint</a>.</span>
WebRTCConnection
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="WebRTCConnection"><span class="type-signature"></span>new WebRTCConnection<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>A WebRTCConnection is a connection from one peer to another encapsulating
an RTCPeerConnection and a SigSession</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3340">lineno 3340</a>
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
<h4 class="name" id="accept"><span class="type-signature"></span>accept<span class="signature">(callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Accept an inbound connection</p>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3646">lineno 3646</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="disable"><span class="type-signature"></span>disable<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>disable webrtc
Disconnect and reset</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3522">lineno 3522</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="enabled"><span class="type-signature"></span>enabled<span class="signature">()</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>WebRTCConnection is enabled</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3534">lineno 3534</a>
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
<h4 class="name" id="enableLocalAV"><span class="type-signature"></span>enableLocalAV<span class="signature">(options, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Enable Local Audio/Video and attach it to the connection</p>
<p>Generally called through setLocalMedia({enable:true})</p>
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
<td class="name"><code>options</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last">
<h6>Properties</h6>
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
<td class="name"><code>audio</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>video</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
</td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.WebRTCConnection.html#callback">module:rtcomm.RtcommEndpoint.WebRTCConnection~callback</a></span>
</td>
<td class="description last"><p>The callback when function is complete.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L4160">lineno 4160</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getState"><span class="type-signature"></span>getState<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>State of the WebRTC, matches an event</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3688">lineno 3688</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="mute"><span class="type-signature"></span>mute<span class="signature">(<span class="optional">audio or video</span>)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Mute a broadcast  (audio or video or both)</p>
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
<td class="name"><code>audio or video</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>By default, this will mute both audio and video if passed with no parameters.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3737">lineno 3737</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="reject"><span class="type-signature"></span>reject<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>reject an inbound connection</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3684">lineno 3684</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="setBroadcast"><span class="type-signature"></span>setBroadcast<span class="signature">(broadcast)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>configure broadcast</p>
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
<td class="name"><code>broadcast</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last">
<h6>Properties</h6>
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
<td class="name"><code>audio</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>video</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="description last"></td>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3714">lineno 3714</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="setLocalMedia"><span class="type-signature"></span>setLocalMedia<span class="signature">(<span class="optional">config</span>, callback)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Apply or update the Media configuration for the webrtc object</p>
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
<span class="param-type">object</span>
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
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>enable</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>broadcast</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last">
<h6>Properties</h6>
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
<td class="name"><code>audio</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>video</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
</td>
</tr>
<tr>
<td class="name"><code>mediaIn</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>mediaOut</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
</td>
</tr>
<tr>
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type"><a href="module-rtcomm.RtcommEndpoint.WebRTCConnection.html#callback">module:rtcomm.RtcommEndpoint.WebRTCConnection~callback</a></span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>The callback when setLocalMedia is complete.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L4118">lineno 4118</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="setMediaIn"><span class="type-signature"></span>setMediaIn<span class="signature">(value)</span><span class="type-signature"></span></h4>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3823">lineno 3823</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<div class="param-desc">
Error Object does not have a src attribute
</div>
</dd>
<dt>
<h4 class="name" id="setMediaOut"><span class="type-signature"></span>setMediaOut<span class="signature">(value)</span><span class="type-signature"></span></h4>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3847">lineno 3847</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<div class="param-desc">
Error Object does not have a src attribute
</div>
</dd>
<dt>
<h4 class="name" id="unmute"><span class="type-signature"></span>unmute<span class="signature">(<span class="optional">audio or video</span>)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>UnMute a broadcast  (audio or video or both)</p>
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
<td class="name"><code>audio or video</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>By default, this will Unmute both audio and video if passed with no parameters.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3770">lineno 3770</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Type Definitions</h3>
<dl>
<dt>
<h4 class="name" id="callback"><span class="type-signature"></span>callback<span class="signature">(success, message)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>This callback is displayed as a global member.</p>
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
<td class="name"><code>success</code></td>
<td class="type">
<span class="param-type">boolean</span>
|
<span class="param-type">MediaStream</span>
</td>
<td class="description last"><p>True or a MediaStream if successful</p></td>
</tr>
<tr>
<td class="name"><code>message</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Empty if success evaluates to true, otherwise failure reason.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3443">lineno 3443</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="webrtcConfig">webrtcConfig</h4>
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
<td class="name"><code>mediaIn</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
</td>
<td class="description last"><p>UI component to attach inbound media stream</p></td>
</tr>
<tr>
<td class="name"><code>mediaOut</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
</td>
<td class="description last"><p>UI Component to attach outbound media stream</p></td>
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
<td class="name"><code>audio</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Broadcast Audio</p></td>
</tr>
<tr>
<td class="name"><code>video</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Broadcast Video</p></td>
</tr>
</tbody>
</table>
</td>
</tr>
<tr>
<td class="name"><code>RTCOfferConstraints</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
</td>
<td class="description last"><p>RTCPeerConnection specific config <a href="http://w3c.github.io/webrtc-pc/">http://w3c.github.io/webrtc-pc/</a></p></td>
</tr>
<tr>
<td class="name"><code>RTCConfiguration</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
</td>
<td class="description last"><p>RTCPeerConnection specific <a href="http://w3c.github.io/webrtc-pc/">http://w3c.github.io/webrtc-pc/</a></p>
<h6>Properties</h6>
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
<td class="name"><code>peerIdentity</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
</td>
</tr>
<tr>
<td class="name"><code>trickleICE</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
true
</td>
<td class="description last"><p>Enable/disable ice trickling</p></td>
</tr>
<tr>
<td class="name"><code>iceServers</code></td>
<td class="type">
<span class="param-type">Array</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
</td>
<td class="description last"><p>Array of strings that represent ICE Servers.</p></td>
</tr>
<tr>
<td class="name"><code>lazyAV</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
true
</td>
<td class="description last"><p>Enable AV lazily [upon connect/accept] rather than during
right away</p></td>
</tr>
<tr>
<td class="name"><code>connect</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
true
</td>
<td class="description last"><p>Internal, do not use.</p></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L3347">lineno 3347</a>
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