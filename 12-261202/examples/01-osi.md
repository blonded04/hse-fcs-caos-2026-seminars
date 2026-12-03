# OSI

a -> b:
* l7: HTTP (tcp, except for HTTP3 (QUIC over UDP)), gRPC (http), DNS, postgres binary protocol (probably http?)
* l4: TCP / UDP
  - tcp is a stream, upd sends raw datagrams
  - tcp has ordering guarantee (seqnum, sequence number + ack(seqnum), acknowledgement)
  - tcp has delivery guarantee
  - tcp has handshake, udp is chanel-less
  - KEEPALIVE, KEEPIDLE, TIMEOUT
* l3: ip
* l2: ethernet
* l1: physical layer

```
|----eth-header----|------ip-header----|---transport-layer-header---|-----application-level-header---|---actual-data---|
```

**Further reading**: Домен коллизий / широковещательный домен / домен маршрутизации.

## DNS

## Domain naming
vk.ru -> ??
* human-readable name
* load-bancing

DNS is hierarchical.

we want to visit dzen.ru while in marocco:
* macbook requests for dzen.ru 
* macbook checs local caches (browser, os-level, with respect TTL)
* macbook goes to os-configured dns
  - ask maroccan dns: "what is dzen.ru"
  - ask maroccan parent dns: "what is dzen.ru"
  - ask maroccan root dns server: "what is dzen.ru"
  - ask egypt .ru dns server: "what is dzen.ru"
  - ask italian mail.ru dns server: "what is dzen.ru"
  - receive 95.163.218.220
