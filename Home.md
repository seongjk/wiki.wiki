== HAProxy Configuration ==
#'''File:''' /etc/haproxy/haproxy.cfg
<blockquote>
<pre>
global
  log 127.0.0.1 local1 notice
  maxconn 4096
  #daemon
  debug
  crt-base /usr/local/haproxy/ssl
</blockquote>
</pre>