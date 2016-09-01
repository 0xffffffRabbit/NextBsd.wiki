IFLIB sysctl functions provide an interface for examining and dynamically changing iflib specific parameters.   It is invoked from the command line using sysctl net.iflib and returns the following parameters:

_verbose_debug_ - If enabled prints debugging information regarding number of packets processed, descriptors cleaned and reclaimed, and transfer segments. 

_rxd_flush_ - Number of times rxd_flush has been called.

_rx_mbuf_null_ - Incremented each time the iflib_rxeof function receives a null mbuf. 

_rx_if_input_ - Number of times iflib_rxeof called if_input.

_rx_zero_len_ - Number of times iflib_rxeof received mbufs of length zero.

_rx_ctx_inactive_ - Number of times iflib_rxeof called with inactive context, i.e. IFF_DRV_RUNNING flag set to zero.

_rx_unavail_ - Number of times iflib_rxeof called iflib_rxd_avail and returned with no available data. 

_fast_intrs_ - Number of times fast interrupts were called. 

_rx_intr_enables_ - Counter incremented each time queue interrupts are enabled after iflib_rxeof returns with zero packets remaining to process. 

_task_fn_rx_ - Number of times receive interrupts are called. 

_intr_msix_ - Number of times msix interrupt is called.

_intr_link_ - Number of times the link interrupt is called.

_encap_txd_encap_fail_ - Number of times isc_txd_encap function returns with a failure error. 

_encap_txq_avail_fail_ - Counter is incremented each time the number of segments is greater than the number of transmit queues available during the function call iflib_encap.

_encap_txd_encap_fail_ - Number of times that isc_txd_encap returns a failure error. 

_encap_load_mbuf_fail_ - Number of times iflib_busdma_load_mbuf_sg returns an error. 

_txq_drain_encapfail_ - Number of times that ifib_encap returns an error value of ENOBUFS.

_txq_drain_notready_- Counter incremented during iflib_txq_drain each time that the drain is not ready. Either !IFF_DRV_RUNNING or !LINK_ACTIVE.
 
_txq_drain_oactive_ - Number of drain oactives. Called in the iflib_txq_drain function.
 
_txq_drain_flushing_ - Incremented each time IFC_QFLUSH flag is set when the iflib_txq_drain function is called.

_fl_refills_ - Incremented whenever the iflib_fl_refill function is called. 

_fl_refills_large_ - Incremented whenever the iflib_fl_refill function is called and the count is greater than 8. 

_rx_allocs_ - Number of receive mbufs allocated. 

_tx_frees_ - Number of times m_free is called to free mbufs due to transmission errors. 

_tx_encap_ - Number of packets encapsulated successfully by isc_txd_encap for transmission. 

_tx_sent_ - Number of packets successfully transmitted. 

_tx_seen_ - Number  of packets that should be transmitted.

_min_tx_latency_ - Default is to defer updates to the doorbell register on transmit. This minimizes transmit latency at the possible expense of throughput. 