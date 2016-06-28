## Packet Transmit and Receive Functions 

IFLIB handles the enqueing, transmiting, and receiving of packets transparently using its internal framework. A developer will need to notify iflib of their driver's unique specifications relating to packet transmission and receptions. This is done by implementing the functions contained in struct if_txrx. 

Note: The void *sc passed as an argument to all of the following functions is a pointer to the driver's softc.

       int (*isc_txd_encap)(void *sc, if_pkt_info_t pi)

iflib_encap places an mbuf onto the iflib transmit queue and initializes the packet information structure if_pkt_info_t, which is sent to the developer defined function isc_txd_encap for transmission. In this section 
a developer will need to:
* Setup the Advanced Context Descriptor for VLAN, CSUM, or TSO 
* Set the EOP descriptor for the packet sent to mark it as done 
* Set the pi->ipi_new_pidx to the next pidx to process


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

          void (*isc_txd_flush) (void *sc, uint16_t qid, uint32_t _pidx_or_credits_)

Update the hardware producer index or increment the descriptors used to _pidx_or_credits_ in queue number _qid_. This is often referred to as poking the doorbell register.

          int (*isc_txd_credits_update) (void *sc, uint16_t qid, uint32_t cidx_init, 
               bool clear)

Notifies iflib of the number of new transmit descriptors that have been made available/processed since the last update for queue _qid_. _cidx_init_ refers to the index value of the last packet processed. _clear_ is true if isc_txd_credits_update is called by iflib_tx_credit_update and false if the function is called by iflib_tx_can_drain. Analogous to a txeof function. 
         
           int (*isc_rxd_available) (void *sc, uint16_t qsid, uint32_t cidx)

Notifies iflib of the number of new descriptors containing new data in queue set _qsid_ starting with index value _cidx_. Analogous to a rxeof function.

           
     
      
