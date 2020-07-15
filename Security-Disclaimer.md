Security Disclaimer
===================

  

Popcorn Linux assumes that it is operating across equally-trusted host systems. This patch-set is intended to initiate discussions and should not be built and loaded onto public (internet-connected) machines. Popcorn Linux, as-is, runs a kernel-based daemon that listens for messages passed to it via a TCP socket. This IP-based message layer is intended for Popcorn testing and development purposes only, given obvious latency and security issues stemming from passing pages and kernel structures over TCP.