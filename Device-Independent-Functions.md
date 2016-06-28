## IFLIB library functions - Device Independent

IFLIB library functions are those used internally by the iflib framework. Developers may wish to use these functions in lieu of writing their own routines. 

Highly Recommend: Use all the iflib functions related to interrupts in your code. 

### Interrupt Functions
iflib_irq_alloc_generic and iflib_softirq_alloc_generic make transparent use of the device independent layer without the need to explicitly call it for tx and rx. While the legacy interrupt allocation function i
Troubleshooting:iflib_irq_alloc_generic, iflib_softirq_alloc_generic, and possibly iflib_irq_alloc should be called from the developer implemented ifdi_msix_intr_assign function.  

       iflib_irq_alloc_generic(if_ctx_t ctx if_irq_t irq, int rid, iflib_intr_type_t 
          type, driver_filter_t *filter, void *filter_arg, int qid, char *name)
Generic interrupt allocation function used primarily for receive and admin/link interrupts. Allocates an interrupt for a particular _irq_ of type [IFLIB_INTR_RX, IFLIB_INTR_LINk, IFLIB_INTR_TX] with an identifying number _rid_ and _name_. Note: drivers with dedicated tx interrupts are expected to install a _filter_ that simply calculates the number of available descriptors (credits).

        int iflib_softirq_alloc_generic(if_ctx_t ctx, int rid, iflib_intr_type_t type, 
Interrupt allocation function used for transmit interrupts.

        int ifliib_irq_alloc(if_ctx_t ctx, if_irq_t irq_info, int rid, driver_filter_t
        filter, void *filter_arg, driver_intr_t handler, void *arg, char *name)
For legacy interrupt use. Allocate an interrupt and install a handler that does not make transparent use of the 
 
        
        iflib_irq_free 
        iflib_link_state_change 
        iflib_admin_intr_deferred 
        iflib_config_gtask_init

### Useful Auxiliary Functions
     void iflib_set_mac(if_ctx_t ctx, uint8_t mac[ETHER_ADDR_LEN])
Registers the device mac with IFLIB

### Commonly Used IFLIB Field Accessors

     void * iflib_get_softc(if_ctx_t ctx) 
Returns a pointer to the hardware driver's softc

     device_t iflib_get_dev(if_ctx_t ctx)
Returns a pointer to the device structure

     if_t iflib_get_ifp(if_ctx_t ctx)
Returns a pointer to the driver's network interface 

     struct ifmedia * iflib_get_media(if_ctx_t ctx)
Returns a pointer to the driver's network interface media structure

     if_softc_ctx_t iflib_get_softc_ctx(if_ctx_t ctx)
 Returns a softc context structure containing device values after initialziation
 Troubleshooting: Values should be initialized in attach_pre or attach_post code section

     if_shared_ctx_t iflib_get_sctx(if_ctx_t ctx) 
Returns a shared context structure containing initialization values for a device

