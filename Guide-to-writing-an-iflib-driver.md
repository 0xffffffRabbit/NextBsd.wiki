## Guide to writing an iflib driver

1. Create the PCI DEVICE ID Table -- This table is used by probe to select devices to load on. Each entry uses the format of PVID($Vendor_Id, $Device_Id, $Subvendor_Id, "$String_Index") with the last entry of all 0s.

Code Example -
    static pci_vendor_info_t $myName_vendor_info_array[] = 
    {
    PVID(IXGBE_INTEL_VENDOR_ID, IXGBE_DEV_ID_82598AF_DUAL_PORT, "Intel(R) PRO/10GbE PCI-Express Network Driver"),
    PVID(IXGBE_INTEL_VENDOR_ID, 

 