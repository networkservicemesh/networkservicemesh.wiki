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
