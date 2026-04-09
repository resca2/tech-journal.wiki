<html>
<body>
<!--StartFragment--><html><head></head><body><h1>NET-330 | Intro to IPv6 – Tech Journal</h1>
<h2>Objective</h2>
<p>Configure IPv6 addressing and routing between a Champlain College host and a Middlebury College host using Cisco Packet Tracer, with VTEL acting as the ISP.</p>
<hr>
<h2>Network Info</h2>

Network | Prefix
-- | --
Champlain College | 2620:E4:C000::/64
Middlebury College | 2001:1890:139D::/64
VTEL ISP | 1800:2200:185::/64


<hr>
<h2>Step I – Configure Champlain Router (CC-R)</h2>
<pre><code>enable
configure terminal
ipv6 general-prefix champ-pre 2620:E4:C000::/64
ipv6 unicast-routing
interface fastethernet0/1
ipv6 address 2620:E4:C000::1/64
no shutdown
exit
</code></pre>
<hr>
<h2>Step II – Configure Champlain Host (SLAAC)</h2>
<ol>
<li>Click <strong>Champlain Host</strong> → <strong>Desktop</strong> → <strong>IP Configuration</strong></li>
<li>Under <strong>IPv6 Configuration</strong>, select <strong>Auto Config</strong></li>
<li>Verify the address populates with <code>2620:e4:c000...</code></li>
<li>Open <strong>Desktop</strong> → <strong>Command Prompt</strong> and run:</li>
</ol>
<pre><code>ping 2620:E4:C000::1
</code></pre>
<hr>
<h2>Step III – Configure Middlebury Router (MC-R) &amp; Host</h2>
<pre><code>enable
configure terminal
ipv6 general-prefix midd-pre 2001:1890:139D::/64
ipv6 unicast-routing
interface fastethernet0/1
ipv6 address 2001:1890:139D::1/64
no shutdown
exit
</code></pre>
<p>Repeat SLAAC auto-config on <strong>Middlebury Host</strong> same as Step II. Verify:</p>
<pre><code>ping 2001:1890:139D::1
</code></pre>
<hr>
<h2>Step IV – Configure VTEL Router</h2>
<pre><code>enable
configure terminal
ipv6 unicast-routing
interface fastethernet0/0
ipv6 address 1800:2200:185::/64 eui-64
no shutdown
exit
</code></pre>
<p>Verify:</p>
<pre><code>show ipv6 interface brief
</code></pre>
<hr>
<h2>Step V – Configure WAN Interfaces on CC-R and MC-R</h2>
<p><strong>CC-R:</strong></p>
<pre><code>interface fastethernet0/0
ipv6 address autoconfig
no shutdown
exit
</code></pre>
<p><strong>MC-R:</strong></p>
<pre><code>interface fastethernet0/0
ipv6 address autoconfig
no shutdown
exit
</code></pre>
<p>Verify addresses on the VTEL network:</p>
<pre><code>show ipv6 interface brief
</code></pre>
<hr>
<h2>Step VI – Enable IPv6 RIP on All 3 Routers</h2>
<p><strong>CC-R and MC-R</strong> (run on both F0/0 and F0/1):</p>
<pre><code>interface fastethernet0/0
ipv6 rip process1 enable
exit
interface fastethernet0/1
ipv6 rip process1 enable
exit
</code></pre>
<p><strong>VTEL Router</strong> (F0/0 only):</p>
<pre><code>interface fastethernet0/0
ipv6 rip process1 enable
exit
</code></pre>
<p>Verify routing tables on all 3 routers:</p>
<pre><code>show ipv6 route
</code></pre>
<hr>
<h2>Submission Screenshots Required</h2>
<ul>
<li><code>show ipv6 route</code> output on <strong>CC-R</strong>, <strong>MC-R</strong>, and <strong>VTEL Router</strong></li>
<li>Successful IPv6 ping from <strong>Champlain Host</strong> to <strong>Middlebury Host</strong></li>
</ul></body></html><!--EndFragment-->
</body>
</html>