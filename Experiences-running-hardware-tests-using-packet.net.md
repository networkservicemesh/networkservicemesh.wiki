# How to use packet.net servers

Different packet.net hardware provides different NIC types.  These NICs can be handed to NSM for distribution to containers.

In general, the principle is the same across flavours.  Each flavour has a bonded interface, because most packet.net users appreciate redundancy.  For temporary testing, we steal a NIC from the bons (which still works as an uplink, because bonding) and use it for our own nefarious purposes.

    # First, lower half of the bond
    ifconfig enp131s0f1 down

    # And pop it out of the bond
    ifenslave -d bond0 enp131s0f1

    # We can pass through the device as-is, it's a perfectly respectable
    # NIC and that will work.  But it's far more interesting to break it
    # using SRIOV into multiple VF devices.  These are connected to
    # each other using the on-NIC switch.
    echo 8 > sriov_numvfs

    # Now, admire our work
    ifconfig -a

# Different server types

Different flavours of server in packet.net have different NIC hardware.  In general, it's helpful (though not required) if you use one of the flavours with bonding.  If you don't use a bonded NIC you will find that you need to keep the PF up and happy as you work (since you want to be able to log in), but VFs can still theoretically be created.  The NICs vary by flavour type, with various Intel and Mellanox NICs available.

## `x1.small.x86`

This  is documented to have 2 X710 (Intel Fortville-class) NICs.  These support SRIOV with up to 64 VFs across both ports.  It's also rather cheap.

However, with CentOS, this reports the error

    [  200.560997] i40e 0000:02:00.1: Allocating 32 VFs.
    [  200.565713] i40e 0000:02:00.1: not enough MMIO resources for SR-IOV
    [  200.571986] i40e 0000:02:00.1: Failed to enable SR-IOV: -12

when you try and create VFs on eno2.  [Here's a problem report for this problem](https://access.redhat.com/solutions/37376) though whether this is precisely the reason for and the solution to the problem is unclear.

(Also, when I started this VM, it didn't set up the bond with both links.)

## `c2.medium.x86`

This has Mellanox ConnectX-4 class NICs in, which support SRIOV with up to 8 VFs (_someone should double-check this_).
