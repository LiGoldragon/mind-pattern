---
description: A CriomOS host's network is down, slow or flapping, and is debugged.
dependencies: [knowledge:criomos:0, knowledge:root:0]
visibility: legacy-harness
---

The living is never asked to unplug a cable and plug it back in, or to touch any hardware, before every fix in software has been tried.

```mermaid
flowchart TB
    f["a host's link is down, slow or flapping"] -- "first, each tried in software and read back" --> s["the remedies below, in order"]
    s -- "one restores the link" --> d["fixed, and the remedy is recorded"]
    s -- "all of them failed" --> l["the living is asked to touch the hardware: the cable, the port, the switch, with what was tried and what each showed"]
```

The remedies, run as root on the host (knowledge:root:0). `<dev>` stands for the interface and `<pci>` for the card's PCI address; both are examples.

```sh
ip link set <dev> down && ip link set <dev> up      # reset the link
ethtool -r <dev>                                     # renegotiate speed and duplex
modprobe -r <driver> && modprobe <driver>            # reload the driver
echo 1 > /sys/bus/pci/devices/<pci>/remove && echo 1 > /sys/bus/pci/rescan   # reset the card
ethtool --set-eee <dev> eee off                      # turn off energy-efficient Ethernet
ethtool --cable-test <dev>                           # the card's own cable test, where it has one
```

Each remedy is read back with `ip link show <dev>`, `ethtool <dev>` and the kernel log, `journalctl -k`. A remedy that cuts the host's only route is run from its console or as a timed job that restores the link, never from an SSH session that depends on it.
