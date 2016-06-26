## Device Dependent Functions
**These are routines that are registered with iflib by the driver that address unique features of a particular device.**

### Mandatory Queue Setup and Teardown 

During iflib attach 

ifdi_queues_alloc is called during the iflib attach routine. vaddrs and paddrs are arrays of virtual and physical addresses respectively of the hardware transmit and receive queues, and if relevant, any command completion queues. nqs is the number of queues per qset. For a driver with one receive queue and one transmit queue nqs would equal 2. The driver is expected to allocate any soft queues that it needs and make note of the hardware queues.

### Optional 
