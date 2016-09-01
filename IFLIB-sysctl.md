IFLIB sysctl functions provide an interface for examining and dynamically changing iflib specific parameters.   It is invoked from the command line using sysctl net.iflib and returns the following parameters:

_verbose_debug_ - If enabled prints debugging information regarding number of packets processed, descriptors cleaned and reclaimed, and transfer segments. 

_rxd_flush_ - Number of times rxd_flush has been called.

_rx_mbuf_null_ - Incremented each time the iflib_rxeof function receives a null mbuf. 

_rx_if_input_ - Number of times iflib_rxeof called if_input.

_rx_zero_len_ - Number of times iflib_rxeof received mbufs of length zero.

_rx_ctx_inactive_ - Number of times iflib_rxeof called with inactive context. IFF_DRV_RUNNING flag set to zero.

_rx_unavail_ - Number of times iflib_rxeof called iflib_rxd_avail and returned with no available data. 

_fast_intrs_ - Number of times fast interrupts were called. 

_rx_intr_enables_ Counter incremented each time queue interrupts are enabled after iflib_rxeof returns with zero packets remaining to process. 

_task_fn_rx_ -

intr_msix
intr_link
encap_txd_encap_fail
encap_txd_avail_fail
encap_load_mbuf_fail
txq_drain_encapfail
txq_drain_notready
txq_drain_oactive
txq_drain_flushing
fl_refills_large
fl_refills
rx_allocs
tx_frees
tx_encap
tx_sent
tx_seen
min_tx_latency