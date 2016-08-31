IFLIB sysctl functions provide an interface for examining and dynamically changing iflib specific parameters.   It is invoked from the command line using sysctl net.iflib and returns the following parameters:

_verbose_debug_ - If enabled prints debugging information regarding number of packets processed, descriptors cleaned and reclaimed, and transfer segments. 

rxd_flush - Number of times rxd flush has been called.

rx_mbuf_null - Incremented each time the iflib_rxeof function receives a null mbuf 

rx_if_input -

rx_zero_len -

rx_ctx_inactive
rx_unavail
fast_intrs
rx_intr_enables
task_fn_rx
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