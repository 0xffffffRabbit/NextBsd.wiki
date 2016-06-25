## Packet Transmit and Receive Functions 

The iflib framework handles the enqueing, transmiting, and receiving of packets transparently using its internal framework. A developer will need to notify iflib of their driver's unique specifications relating to packet transmission and receptions. This is done by implementing the functions contained in struct if_txrx. 

      typedef struct if_txrx {
          int (*ift_txd_encap)(void *, if_pkt_info_t);
          void (*ift_txd_flush)(

      } *if_txrx_t; 