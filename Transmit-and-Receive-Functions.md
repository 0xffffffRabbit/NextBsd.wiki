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

Note: The void *sc passed as an argument to all of the following functions is a pointer to the driver's softc.
      int (*isc_txd_encap)(void *sc, if_pkt_info_t pi)

iflib_encap places an mbuf onto the iflib transmit queue and initializes the packet information structure if_pkt_info_t, which is sent to the developer defined function isc_txd_encap for transmission.  

       typedef struct if_pkt_info {
	    uint32_t			ipi_len;	        /* packet length */
	    bus_dma_segment_t	        *ipi_segs;      /* physical addresses */
	    uint16_t			ipi_qsidx;      /* queue set index */
	    uint16_t			ipi_nsegs;	/* number of segments */
	    uint16_t			ipi_ndescs;	/* number of descriptors used by encap */
	    uint16_t			ipi_flags;	/* iflib per-packet flags */
	    uint32_t			ipi_pidx;	/* start pidx for encap */
	    uint32_t			ipi_new_pidx;   /* next available pidx post-encap */
	    /* offload handling */
	    uint64_t			ipi_csum_flags;	/* packet checksum flags */
	    uint16_t			ipi_tso_segsz;	/* tso segment size */
	    uint16_t			ipi_mflags;	/* packet mbuf flags */
	    uint16_t			ipi_vtag;	/* VLAN tag */
	    uint16_t			ipi_etype;	/* ether header type */
	    uint8_t			ipi_ehdrlen;	/* ether header length */
	    uint8_t			ipi_ip_hlen;	/* ip header length */
	    uint8_t			ipi_tcp_hlen;	/* tcp header length */
	    uint8_t			ipi_tcp_hflags;	/* tcp header flags */
	    uint8_t			ipi_ipproto;	/* ip protocol */
	    /* implied padding */
        } *if_pkt_info_t;



     
      
