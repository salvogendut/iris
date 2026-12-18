# An empty Octane Ethernet port keeps the IOC3 PHY present with no carrier

With `--device none@ethernet` NetBSD's `icsphy` used to report an active
100baseTX link on `iec0`. The ICS1890 starts with its peer up. Skipping
`attach` for an empty port left that default intact.

Set the backend link down in the Octane machine when `Link::with_gateway`
returns `None`. The guest still probes PHY address 1. Both the MII status
and QuickPoll registers must report no link across MAC and PHY resets,
including when software forces a speed. In machine tests, set the network
after clearing `cfg.devices`, which also clears the Ethernet port selection.
