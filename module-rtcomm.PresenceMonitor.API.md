<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: PresenceMonitor</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="module-rtcomm.html">rtcomm</a>.</span>
PresenceMonitor
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="PresenceMonitor"><span class="type-signature"></span>new PresenceMonitor<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>This object can only be created with the <a href="module-rtcomm.EndpointProvider.html#getPresenceMonitor"><code>getPresenceMonitor</code></a> function.
</p><p></p>
<p>The PresenceMonitor object provides an interface for the UI Developer to monitor presence of
other EndpointProviders that have published their presence w/ the
<a href="module-rtcomm.EndpointProvider.html#publishPresence"><code>publishPresence</code></a> function.</p>
<p>Once created, it is necessary to 'add' a topic to monitor.  This topic can be nested and will
look something like: 'us/agents' in order to monitor the presence of agents in the US.  </p>
<p>This can go as deep as necessary.</p>
<p>The presenceData is kept up to date in the PresenceMonitor.getPresenceData() object.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2266">lineno 2266</a>
</li>
</ul></dd>
</dl>
<h5>Fires:</h5>
<ul>
<li><a href="module-rtcomm.PresenceMonitor.html#event:updated">module:rtcomm.PresenceMonitor#event:updated</a></li>
</ul>
<h5>Example</h5>
<pre class="prettyprint"><code>// After creating and initializing the EndpointProvider (EP)
var presenceMonitor = EP.getPresenceMonitor();
presenceMonitor.add('us/agents');
var presenceData = presenceMonitor.getPresenceData();</code></pre>
</dd>
</div>
<h3 class="subsection-title">Extends</h3>
<ul>
<li><a href="module-rtcomm.util.RtcommBaseObject.html">module:rtcomm.util.RtcommBaseObject</a></li>
</ul>
<h3 class="subsection-title">Classes</h3>
<dl>
<dt><a href="module-rtcomm.PresenceMonitor.PresenceNode.html">PresenceNode</a></dt>
<dd></dd>
</dl>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="add"><span class="type-signature"></span>add<span class="signature">(topic)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Add a topic to monitor presence on</p>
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
<td class="name"><code>topic</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>A topic/group to monitor, ex. 'us/agents'</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2336">lineno 2336</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="destroy"><span class="type-signature"></span>destroy<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Destroy the PresenceMonitor
Unsubscribes from presence topics</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2449">lineno 2449</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getPresenceData"><span class="type-signature"></span>getPresenceData<span class="signature">()</span><span class="type-signature"> &rarr; {array.&lt;<a href="module-rtcomm.PresenceMonitor.PresenceNode.html">module:rtcomm.PresenceMonitor.PresenceNode</a>>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Get an array representing the presence data</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2405">lineno 2405</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>PresenceData</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">array.&lt;<a href="module-rtcomm.PresenceMonitor.PresenceNode.html">module:rtcomm.PresenceMonitor.PresenceNode</a>></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getRootNode"><span class="type-signature"></span>getRootNode<span class="signature">(topic)</span><span class="type-signature"> &rarr; {PresenceNode}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return the root presenceNode if it exists.</p>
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
<td class="name"><code>topic</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2414">lineno 2414</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The root PresenceNode for a topic (if it already exists)</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">PresenceNode</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="remove"><span class="type-signature"></span>remove<span class="signature">(topic)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Remove a topic to monitor</p>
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
<td class="name"><code>topic</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>A topic/group to monitor, ex. 'us/agents'</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js">rtcomm/EndpointProvider.js</a>
<span>, </span>
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2371">lineno 2371</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Events</h3>
<dl>
<dt>
<h4 class="name" id="event:updated">updated</h4>
</dt>
<dd>
<div class="description">
<p>The presenceData has been updated.</p>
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
<span class="param-type">module:rtcomm.presenceData</span>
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
<a href="https://github.com/WASdev/lib.rtcomm.clientjs/blob/develop/rtcomm/EndpointProvider.js#L2285">lineno 2285</a>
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