## progress

* framed dispatch class to serve as program entry point and bootstrap for demo

  - used to bootstrap demo: spin up clients and server

  - assigns communication pairs of clients for demo

  - runs as CDN for clients to retrieve the public keys of servers

* adopting stateless approach for client

  - exception for error logging (debug)

* borrowing listen-eval-print-loop from erlang

* functional design approach to simplify design

* server responsible for maintaining and validating state

## roadblocks

* TODO:

* socket programming

* figure out how to spin up terminal sessions