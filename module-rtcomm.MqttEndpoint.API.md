<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Class: MqttEndpoint](#class-mqttendpoint)
  - [
rtcomm.
MqttEndpoint
](#rtcomm
mqttendpoint)
      - [new MqttEndpoint()](#new-mqttendpoint)
    - [Extends](#extends)
    - [Methods](#methods)
      - [destroy()](#destroy)
      - [publish(topic, message)](#publishtopic-message)
      - [subscribe(topic)](#subscribetopic)
      - [unsubscribe(topic)](#unsubscribetopic)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: MqttEndpoint</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="module-rtcomm.html">rtcomm</a>.</span>
MqttEndpoint
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="MqttEndpoint"><span class="type-signature"></span>new MqttEndpoint<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>This object should only be created with the <a href="module-rtcomm.EndpointProvider.html#getMqttEndpoint"><code>getRtcommEndpoint</code></a> function.
</p><p>
The MqttEndpoint object provides an interface to directly subscribe and publish MQTT messages.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="EndpointProvider.js.html">rtcomm/EndpointProvider.js</a>, <a href="EndpointProvider.js.html#line1222">line 1222</a>
</li></ul></dd>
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
<h4 class="name" id="destroy"><span class="type-signature"></span>destroy<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Destroy the MqttEndpoint</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="EndpointProvider.js.html">rtcomm/EndpointProvider.js</a>, <a href="EndpointProvider.js.html#line1275">line 1275</a>
</li></ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="publish"><span class="type-signature"></span>publish<span class="signature">(topic, message)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>publish a message to topic</p>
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
<td class="description last"><p>A string that represents an MQTT topic</p></td>
</tr>
<tr>
<td class="name"><code>message</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>a String that is a message to be published</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="EndpointProvider.js.html">rtcomm/EndpointProvider.js</a>, <a href="EndpointProvider.js.html#line1269">line 1269</a>
</li></ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="subscribe"><span class="type-signature"></span>subscribe<span class="signature">(topic)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>subscribe to a topic</p>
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
<td class="description last"><p>A string that represents an MQTT topic</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="EndpointProvider.js.html">rtcomm/EndpointProvider.js</a>, <a href="EndpointProvider.js.html#line1241">line 1241</a>
</li></ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="unsubscribe"><span class="type-signature"></span>unsubscribe<span class="signature">(topic)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>unsubscribe from  a topic</p>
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
<td class="description last"><p>A string that represents an MQTT topic</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="EndpointProvider.js.html">rtcomm/EndpointProvider.js</a>, <a href="EndpointProvider.js.html#line1255">line 1255</a>
</li></ul></dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>