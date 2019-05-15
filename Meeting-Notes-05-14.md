* Settled on using Python

  - limited familiarity but accessible and available networking and encryption libraries

* Prioritize implementing final server features

* No dialing protocol

  - separate server will be queried by clients to assign matches; this can be the same server as CDN described in the paper that shares the public keys of the servers; sufficient for demo

* Networking capacity being limited to client-server

  - single server initially: mix chain will be left as a stretch goal

  - simulate multiple servers and onion encryption by unified server providing many public keys and iterating over

* Need to review socket programming and use of encryption libraries

* Next steps: Build up task-board, divvy duties, and construct UML