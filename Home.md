Welcome to the Tor-Enabled-Linux wiki!
h1. How to setup a TOR enabled linux host

* Install tor
<pre><code class="bash">
sudo nano apt-get update
sudo nano apt-get install tor 
</code></pre>

* Into file config tor
<pre><code class="bash">
sudo nano /etc/torrc or /etc/tor/torrc
</code></pre>

* Config file tor
<pre><code class="bash">
VirtualAddrNetwork 10.192.0.0/10
AutomapHostsOnResolve 1
TransPort 9040
DNSPort 53 
</code></pre>

* Create file firewall with name toriptables.sh 
<pre><code class="bash">
sudo nano toriptables.sh
</code></pre>

* Config firewall toriptables.sh 
<pre><code class="bash">
#!/bin/sh
# destinations you don’t want routed through Tor
NON_TOR="192.168.0.0/16" 
# the UID Tor runs as
TOR_UID="104" 
# Tor’s TransPort
TRANS_PORT="9040" 
iptables -F
iptables -t nat -F
iptables -t nat -A OUTPUT -m owner --uid-owner $TOR_UID -j RETURN
iptables -t nat -A OUTPUT -p udp --dport 53 -j REDIRECT --to-ports 53
for NET in $NON_TOR 127.0.0.0/9 127.128.0.0/10; do
iptables -t nat -A OUTPUT -d $NET -j RETURN
done
iptables -t nat -A OUTPUT -p tcp --syn -j REDIRECT --to-ports $TRANS_PORT
iptables -A OUTPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
for NET in $NON_TOR 127.0.0.0/8; do
iptables -A OUTPUT -d $NET -j ACCEPT
done
iptables -A OUTPUT -m owner --uid-owner $TOR_UID -j ACCEPT
iptables -A OUTPUT -j REJECT

</code></pre>

* Chmod and run file firewall toriptables.sh
<pre><code class="bash>
chmod 755 toriptables.sh
./toriptables.sh 
</code></pre>

* Check file firewall toriptables.sh
<pre><code class="bash>
iptables -L
</code></pre>

* Run tor 
<pre><code class="bash>
/etc/init.d/tor start
</code></pre>

* Check tor
<pre><code class="bash">
wget http://ipinfo.io/ip -qO -
</code></pre>