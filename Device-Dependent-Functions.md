## Device Dependent Functions
**These are routines that are registered with iflib by the driver that address unique features of a particular device.**

### Mandatory Queue Setup and Teardown 

During iflib attach ifdi_tx_queues_alloc and ifdi_rx_queues_alloc are called to create the transmit and receive queues respectively. The driver is responsible for allocating these queues using:

`int ifdi_tx_queues_alloc(if_ctx_t ctx,  caddr_t *vaddrs, uint64_t *paddrs, int nqs,
                          int nqsets)`
`int ifdi_rx_queues_alloc(if_ctx_t ctx,  caddr_t *vaddrs, uint64_t *paddrs, int nqs, int nqsets) 

_vaddrs_ and _paddrs_ are arrays of virtual and physical addresses respectively of the hardware transmit and receive queues. If relevant, receiving queues may include any command completion queues, mailbox queues, and event queues. _nqs_ is the number of queues/rings for transmit or receive. _nqsets_ refers to the number of queue instances. For example a driver with 3 transmit, receive, and mailbox queues, would have nqs of 1 for ifdi_tx_queues_alloc, nqs of 2 for ifdi_rx_queues_alloc and nqset of 3 for both.  

     void ifdi_queues_free(if_ctx_t ctx)
The driver is expected to free any memory that it allocated in both ifdi_tx_queues_alloc and ifdi_rx_queues_alloc. 


### Optional 
