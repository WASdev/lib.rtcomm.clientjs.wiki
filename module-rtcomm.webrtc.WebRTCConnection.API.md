<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: WebRTCConnection</h1>
<section>
<header>
<h2>
WebRTCConnection
</h2>
<div class="class-description"><p>A WebRTCConnection is a connection from one peer to another encapsulating
an RTCPeerConnection and a SigSession</p></div>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="WebRTCConnection"><span class="type-signature">&lt;private> </span>new WebRTCConnection<span class="signature">(<span class="optional">context</span>, <span class="optional">audio</span>, <span class="optional">video</span>, <span class="optional">data</span>, toEndpointID, <span class="optional">context</span>, <span class="optional">channel</span>, <span class="optional">message</span>)</span><span class="type-signature"></span></h4>
</dt>
<dd>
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
<td class="name"><code>context</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Option Context for the page</p></td>
</tr>
<tr>
<td class="name"><code>audio</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>We want audio in our PeerConnection</p></td>
</tr>
<tr>
<td class="name"><code>video</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>We want Video in our PeerConnection</p></td>
</tr>
<tr>
<td class="name"><code>data</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>We want Data in our PeerConnection</p></td>
</tr>
<tr>
<td class="name"><code>toEndpointID</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>WHO We want to connect to</p></td>
</tr>
<tr>
<td class="name"><code>context</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>A string representing an app/context/url  we are connecting from</p></td>
</tr>
<tr>
<td class="name"><code>channel</code></td>
<td class="type">
<span class="param-type">ibmrtc.rtcomm.RtcChannel</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Channel to attach to</p></td>
</tr>
<tr>
<td class="name"><code>message</code></td>
<td class="type">
<span class="param-type">ibmrtc.rtcomm.RtcMessage</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>optional message to process on instantiation</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/WebRTCConnection.js">WebRTCConnection.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/WebRTCConnection.js#L50">lineno 50</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<dl>
<dt>
<div class="param-desc">
Throws new Error Exception if invalid arguments
</div>
</dt>
<dt>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">String</span>
</dd>
</dl>
</dt>
</dl>
</dd>
</div>
<h3 class="subsection-title">Members</h3>
<dl>
<dt>
<h4 class="name" id="EVENTS"><span class="type-signature"></span>EVENTS<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Constant EVENT NAME of state  (note lowercase)</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/WebRTCConnection.js">WebRTCConnection.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/WebRTCConnection.js#L104">lineno 104</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getLogLevel"><span class="type-signature"></span>getLogLevel<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>gets loglevel for the whole webrtc module</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/WebRTCConnection.js">WebRTCConnection.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/WebRTCConnection.js#L127">lineno 127</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="name"><span class="type-signature">&lt;constant> </span>name<span class="type-signature"></span></h4>
</dt>
<dd>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/WebRTCConnection.js">WebRTCConnection.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/WebRTCConnection.js#L54">lineno 54</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="nodeConnection"><span class="type-signature"></span>nodeConnection<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Default parameter definition</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/WebRTCConnection.js">WebRTCConnection.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/WebRTCConnection.js#L59">lineno 59</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="onEvent"><span class="type-signature"></span>onEvent<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>define our callbacks</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/WebRTCConnection.js">WebRTCConnection.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/WebRTCConnection.js#L76">lineno 76</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="setLogLevel"><span class="type-signature"></span>setLogLevel<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Changes loglevel for the whole webrtc module</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/WebRTCConnection.js">WebRTCConnection.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/WebRTCConnection.js#L125">lineno 125</a>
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