<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Class: Chat](#class-chat)
  - [
rtcomm.RtcommEndpoint.
Chat
](#rtcommrtcommendpoint
chat)
      - [new Chat()](#new-chat)
    - [Extends](#extends)
    - [Methods](#methods)
      - [accept()](#accept)
      - [disable()](#disable)
      - [enable(message)](#enablemessage)
      - [reject()](#reject)
      - [send(message)](#sendmessage)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Chat</h1>
<section>
<header>
<h2>
<span class="ancestors"><a href="module-rtcomm.html">rtcomm</a><a href="module-rtcomm.RtcommEndpoint.html">.RtcommEndpoint</a>.</span>
Chat
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Chat"><span class="type-signature"></span>new Chat<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>A Chat is a connection from one peer to another to pass text back and forth</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="EndpointProvider.js.html">rtcomm/EndpointProvider.js</a>, <a href="EndpointProvider.js.html#line75">line 75</a>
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
<h4 class="name" id="accept"><span class="type-signature"></span>accept<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Accept an inbound connection</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="EndpointProvider.js.html">rtcomm/EndpointProvider.js</a>, <a href="EndpointProvider.js.html#line154">line 154</a>
</li></ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="disable"><span class="type-signature"></span>disable<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>disable chat</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="EndpointProvider.js.html">rtcomm/EndpointProvider.js</a>, <a href="EndpointProvider.js.html#line172">line 172</a>
</li></ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="enable"><span class="type-signature"></span>enable<span class="signature">(message)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Send a message if connected, otherwise,
enables chat for subsequent RtcommEndpoint.connect();</p>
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
<td class="name"><code>message</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Message to send when enabled.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="EndpointProvider.js.html">rtcomm/EndpointProvider.js</a>, <a href="EndpointProvider.js.html#line107">line 107</a>
</li></ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="reject"><span class="type-signature"></span>reject<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Reject an inbound session</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="EndpointProvider.js.html">rtcomm/EndpointProvider.js</a>, <a href="EndpointProvider.js.html#line166">line 166</a>
</li></ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="send"><span class="type-signature"></span>send<span class="signature">(message)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>send a chat message</p>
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
<td class="name"><code>message</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>Message to send</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy"><li>
<a href="EndpointProvider.js.html">rtcomm/EndpointProvider.js</a>, <a href="EndpointProvider.js.html#line188">line 188</a>
</li></ul></dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>