## Packet Transmit and Receive Functions 

The iflib framework handles the enqueing, transmiting, and receiving of packets transparently using its internal framework. A developer will need to notify iflib of their driver's unique specifications relating to packet transmission and receptions. This is done by implementing the functions contained in struct if_txrx. 

      typedef struct if_txrx {
          int (*ift_txd_encap)(void *, if_pkt_info_t);
          void (*ift_txd_flush)(void *, uint16_t, uint32_t);
          int (*ift_txd_credits_update)(void *, uint16_t, uint32_t, bool); 

          int (*ift_rxd_availabe)(void *, uint16_t qsidx, uint32_t pidx);
          int (*ift_rxd_pkt_get)(void *, if_rxd_info_t ri); 
          void (*ift_rxd_refill)(void *, uint16_t qsidx, uint8_t flidx, uint32_t pidx); 
          int (*ift_legacy_intr)(void *); 
      } *if_txrx_t; 

      int (*isc_txd_encap)(void *sc, if_pkt_info_t pi)

iflib_encap places an mbuf onto the iflib transmit queue and initializes some fields of the packet information structure if_pkt_info_t, which is sent to the developer defined function isc_txd_encap.    
     

