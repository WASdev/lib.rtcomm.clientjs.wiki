<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: RtcommService</h1>
<section>
<header>
<h2>
RtcommService
</h2>
<div class="class-description"><p>Low level service used to create the RtcommService which connects
via mqtt over WebSockets to a server passed via the config object.</p></div>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="RtcommService"><span class="type-signature">&lt;private> </span>new RtcommService<span class="signature">(config)</span><span class="type-signature"></span></h4>
</dt>
<dd>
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
<td class="name"><code>config</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last"><p>Config object for RtcService</p>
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
<td class="description last"><p>MQ Server for mqtt.</p></td>
</tr>
<tr>
<td class="name"><code>port</code></td>
<td class="type">
<span class="param-type">integer</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
1883
</td>
<td class="description last"><p>Server Port</p></td>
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
<td class="description last"><p>Unique user id representing user</p></td>
</tr>
<tr>
<td class="name"><code>connectorTopicName</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
</td>
<td class="default">
</td>
<td class="description last"><p>Default topic to register with ibmrtc Server</p></td>
</tr>
<tr>
<td class="name"><code>myTopic</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
</td>
<td class="description last"><p>Optional myTopic, defaults to a hash from userid</p></td>
</tr>
<tr>
<td class="name"><code>credentials</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
</td>
<td class="description last"><p>Optional Credentials for mqtt server.</p></td>
</tr>
<tr>
<td class="name"><code>on</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="attributes">
</td>
<td class="default">
</td>
<td class="description last"><p>Called when an inbound message needs
'message' --&gt; {'fromEndpointID': 'string', content: 'string'}</p></td>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/connection/RtcommService.js">connection/RtcommService.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/connection/RtcommService.js#L24">lineno 24</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<dl>
<dt>
<div class="param-desc">
- Throws new Error Exception if invalid arguments.
</div>
</dt>
<dt>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
</dt>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="connect"><span class="type-signature"></span>connect<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>connect()</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/connection/RtcommService.js">connection/RtcommService.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/connection/RtcommService.js#L125">lineno 125</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="send"><span class="type-signature"></span>send<span class="signature">(message, <span class="optional">toTopic</span>, onSuccess, onFailure)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Send a Message</p>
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
<td class="name"><code>message</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="attributes">
</td>
<td class="description last"><p>RtcMessage to send.</p></td>
</tr>
<tr>
<td class="name"><code>toTopic</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"><p>Topic to send to.  Testing Only.</p></td>
</tr>
<tr>
<td class="name"><code>onSuccess</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="attributes">
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>onFailure</code></td>
<td class="type">
<span class="param-type">function</span>
</td>
<td class="attributes">
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/connection/RtcommService.js">connection/RtcommService.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/connection/RtcommService.js#L194">lineno 194</a>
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