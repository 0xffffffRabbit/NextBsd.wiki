## IFLIB library functions - Device Independent

IFLIB library functions are those used internally by the iflib framework. Developers may wish to use these functions in lieu of writing their own routines. 

Highly Recommend: Use all the iflib functions related to interrupts in your code. 

### Interrupt Functions

       iflib_irq_alloc_generic(if_ctx_t ctx if_irq_t irq, int rid, iflib_intr_type_t 
          type, driver_filter_t *filter, void *filter_arg, int qid, char *name)
Interrupt allocation function specifying interrupt _type__[IFLIB_INTR_TX, IFLIB_INTR_RX, IFLIB_INTR_ADMIN]
interrupt handler function _filter_, handler function args _filter_args_, id number _qid_, 
and identifying name _name_. 

        int ifliib_irq_alloc(if_ctx_t ctx, if_irq_t irq_info, int rid, driver_filter_t
        filter, void *filter_arg, driver_intr_t handler, void *arg, char *name)
For legacy interrupt use. Allocate an interrupt and install a handler that ............................................
 
        iflib_softirq_alloc_generic 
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

