# Sonos and Spanning Tree Protocol: Addressing Legacy STP Path Costs in Modern Networks

**Philip Cartier**

## Introduction

The advent of home networking has made home networks increasingly important. Reliable home networks have become essential for many smart homes and installations with Sonos multi-room audio systems. Despite its importance, an annoying problem has been consistently reported by network designers and implementers: certain legacy Sonos networking configurations use IEEE 802.1D STP with legacy STP path costs (original Fast Ethernet path cost = 10, newer short path cost = 19, long path cost = 200,000). Especially, if there are intermediate switches in between, this can cause issues (interestingly, Rapid Spanning Tree Protocol (RSTP) is the default on most Ubiquiti (UniFi) switches, and the path costs cannot be changed persistently…). In this paper we provide an in depth analysis of this problem including root causes, implications and solution strategies. [1][3][4][8]

## Understanding Sonos Systems and Their Network Demands

Like many smart devices, Sonos requires a good quality connection to the network, either Wi-Fi or Ethernet. Many Sonos installations are done using SonosNet which is Sonos’ own wireless mesh network. There are some Sonos devices that are no longer being made that utilise SonosNet though, to push audio content around your home Sonos recommend using an Ethernet or Wi-Fi connection. [5]

Audio systems like Sonos work off the idea of good timing – all speakers must sync up to play the exact same song at the exact same time. This means that networks with Sonos devices must be extremely reliable. If anything goes amiss during the transition times in Spanning Tree the listener might hear interference or “drop out” or experience other strange symptoms.

## The Role of Spanning Tree Protocol (STP) in Network Stability

STP prevents Layer 2 loops by:

- Electing a root bridge.
- Calculating the shortest path from each non-root bridge to the root bridge
- Making redundant paths on a switch choose which path to forward traffic along (to the root bridge) and put the other paths in a state where they do not forward traffic (blocking) to prevent network loops.

STP must run through its convergence mechanism when there’s a change that affects the forwarding topology (switch addition, port deletion, link failure, etc.). On legacy STP networks, affected non-edge ports typically spend 30 seconds in listening and learning states before forwarding. This can be troublesome if you need connectivity restored sooner. Legacy STP convergence can take 50 seconds or so in a failure scenario where the previous topology information must age out. [2] RSTP was introduced in 2001 and permits significantly faster STP convergence (usually less than 10 seconds, and almost instantaneous for point-to-point links if the correct configuration is applied).

Since RSTP is backwards compatible with legacy STP, it’s possible that devices in your network which use legacy STP BPDUs could be plugged into ports which have been enabled for RSTP, this could result in less than optimal performance from the RSTP (specifically, less than optimal convergence performance). It’s worth noting that convergence performance (the time it takes for the network to converge after a failure or after making a change to the network) is determined by the protocol's convergence mechanisms and timers, not directly by the path costs. RSTP can use proposal/agreement to converge without waiting for the traditional forwarding-delay timers. [2]

## The Legacy STP Path Cost Issue with Sonos

Complaints about Sonos products utilising legacy STP path costs have been raised by a number of network engineers. It appears that some of the older Sonos S2 products utilised older STP path costs when participating in spanning tree. The original IEEE 802.1D specification allocated a path cost of 10 for Fast Ethernet whereas the newer (short) path cost algorithm would allocate a higher path cost of 19. In stark contrast the (long) path cost algorithm allocates a massive path cost of 200,000!?! Even in light of this, Sonos still recommend configuring managed switches with the short path-cost method and a manually assigned cost of 10 on Sonos-facing ports. It should be noted that we are unaware of the actual STP path costs being applied by the current range of Sonos S2 products. [1][3][8][11]

- **Mismatched path costs:** STP is meant to calculate the shortest (least cost) path to the root bridge. If some devices on your network implement STP differently than others (e.g. some devices use the short, some the long, some a user-assigned cost of 10) the network could elect a lower-cost path that is not the best performing path (e.g. from your switching infrastructure through the Sonos wireless mesh instead of directly to your wired Sonos product, even if your Sonos product is connected to a faster wired network)
- **Convergence delays:** This case is more related to legacy STP behavior than to the path cost methods per se. Switch convergence can take longer when running with the legacy STP. Changes in the network topology may lead to more than one convergence. The forwarding delays apply to the ports that are going to come up next and do not start again from the beginning for each switch hop.
- **Network instability:** In a situation where STP is enabled, if a network with devices employing different methods for calculating STP path costs experiences a scenario that necessitates spanning tree recalculation (change in the network topology due to added new devices, link failure, etc.), that network could experience interruptions during that period (typically 30 seconds for affected legacy STP ports, and sometimes close to 50 seconds before the network “converges”). It’s important to note that STP cost methods alone don’t create broadcast storms or redundant paths. A forwarding loop can persist if STP is disabled, BPDUs aren't handled correctly, or another redundant bridging path is not controlled.

## Impact on Mixed Wired and Wireless Deployments

Networks that incorporate Sonos devices that form a wireless mesh over wired connections and participate in STP could see significant disruptions if path costs and STP timers are not correctly configured. Networks with a high concentration of Sonos wireless meshed devices could see preferential treatment of wireless over wired, which could lead to performance issues given the decreased reliability and scalability of SonosNet. Unsteadily configured STP could see excessive interruptions as the network continues to experience transient changes in the spanning tree topology. Additionally, broadcast storms could be experienced as flooded Layer 2 traffic circulates through an uncontrolled forwarding loop:

- **Wired vs wireless:** Make sure that this doesn’t negatively impact your network performance. Depending on your Sonos setup (for example some Sonos products can use a wireless network for connectivity) the machine with the lowest path cost to the root might not always be the product with the most reliable or best performing connection. This might result in inferior audio quality and performance.
- **Block ports:** This is by design with STP (to prevent bridging loops), the issue here is that STP may choose to put unexpected ports in the blocking state or change the forwarding topology too frequently.
- **Broadcast storm potential:** Multiple S2 products wired to the same Layer 2 network and wirelessly bridged could create a redundant path. If STP fails to block that path, frames can be continually forwarded, leading to broadcast storms.

### Illustrative Layer 2 topology

```mermaid
flowchart TB
    subgraph U["Uncontrolled redundant paths"]
        direction TB
        R1["Managed switch / root bridge"] ---|Ethernet| A1["Sonos A"]
        R1 ---|Ethernet| B1["Sonos B"]
        A1 ---|SonosNet forwarding| B1
    end

    subgraph S["Loop-free forwarding topology"]
        direction TB
        R2["Managed switch / root bridge"] ---|Ethernet forwarding| A2["Sonos A"]
        R2 ---|Ethernet forwarding| B2["Sonos B"]
        A2 -.- X["Example: non-forwarding path"]
        X -.- B2
    end

    classDef endpoint fill:#e8eff7,stroke:#64748b,color:#18283b
    classDef root fill:#223d59,stroke:#223d59,color:#ffffff
    classDef blocked fill:#fbeeea,stroke:#b44c3c,color:#7b3025
    class A1,B1,A2,B2 endpoint
    class R1,R2 root
    class X blocked
    linkStyle 0,1,2 stroke:#b44c3c,stroke-width:2px
    linkStyle 3,4 stroke:#257a6a,stroke-width:2px
    linkStyle 5,6 stroke:#64748b,stroke-width:2px,stroke-dasharray:5 4
```

*Figure 1.* When both of the Ethernet connections and the SonosNet link forward L2 traffic, it creates a potential loop condition. In the second example, one of the backup paths does not forward traffic (it’s in blocking state) to prevent a potential loop. What’s blocking in the second example depends on the outcomes of Spanning-Tree elections (based on Bridge ID), path costs, etc.

## Challenges with UniFi (Ubiquiti) Networks

As scaling personal networks continues to expand so does the interest in UniFi scalable, highly management capable solutions. One important consideration when planning a network with a Sonos installation is that:

- **Default to RSTP:** When using a UniFi Managed Switch, ensure it’s operating in RSTP mode as this is the default and preferred mode. RSTP is designed to work with legacy STP but this may affect rapid topology change times on a port configured for legacy STP. [2][4]
- **Non-editable path costs:** Path costs cannot be adjusted on UniFi switches. If you wanted to use the same settings as on the Sonos network, this would be an issue. [8]
- **Topologies with a mix of wired and wireless Sonos devices:** These can result in lots of changes if SonosNet or another wireless bridge introduces redundant paths or unstable bridge links, leading to many STP events. This isn’t an argument to switch to legacy STP though just that you should understand your topology, what STP settings are allowed and what happens when you change them!

## Recommended Settings and Best Practices

Ubiquiti-recommended configuration for a Sonos network typically is either wired-only or wireless-only. According to Sonos (and now supported in S2), you can even disable SonosNet and run Ethernet-connected Sonos products and other Sonos products connected directly to the existing Wi-Fi network. [4][5][6] Ubiquiti’s official recommendation, however, remains conservative of this configuration.

Ensure that all Sonos wired connected devices are plugged into ports that are running on STP (prefer RSTP where supported).

### Global Network Settings

- **Enable IoT Auto-Discovery (mDNS):** if you need auto discovery of services on other networks, enable IoT Auto-Discovery (mDNS) (Sonos recommends that all clients running the Sonos app and Sonos devices are on the same VLAN anyway, and mDNS alone does not handle all Sonos discovery and control across VLANs) [7]
- **Multicast Filtering (IGMP Snooping):** Enable multicast filtering where appropriate, as it will help with multicast traffic. Note multicast and broadcast traffic restriction requirements as some devices may need multicast and broadcast traffic.
- **Multicast Enhancement:** If needed, try turning on Multicast Enhancement on the wireless network if available. This will allow UniFi’s WiFi to provide unicast streams to clients if they’re capable. Note: This setting is not IGMPv3. [10]
- **Multicast and Broadcast Control:** Turn off multicast and broadcast control on the relevant wireless network if it prevents required discovery or control traffic, or configure appropriate exceptions. Consider impact on devices that require multicast and broadcast.
- **Spanning Tree:** Set Spanning Tree in the Networks section under Global Switch Settings to RSTP (based on my testing and UniFi’s documentation).

If you have managed switches that you cannot apply the Global Switch Settings to, use RSTP on those managed switches. Make sure that on any managed switches that your Sonos units are connected to that you do not disable STP!

### Controlled Exception: Disabling STP on a Sonos-Facing Port

Some people have reported better performance (interoperability issues) when disabling STP on the port connected to a Sonos device. NOTE: Do not use this as the default configuration as it does not follow best practices laid out by Sonos for managed switches. Consider it only after testing the supported configuration and verifying the port connects to a single, non-bridging endpoint. Never disable STP on an uplink, trunk, or active SonosNet bridging path.

Document the configuration specifics - Include details of all workarounds to ensure adequate security and proper spanning tree operation in the unlikely event that an exception needs to be made (more on this in the next section)

- **Topology and inventory:** Document logical and physical diagrams of the network including VLANs, switch firmware, switch models, MAC addresses etc. Make sure the Sonos device is not acting as a bridge. SonosNet might need to be turned off (check if turning off the Wi-Fi radio on wired Sonos devices impacts bonded home theaters).
- **MAC Binding:** Based on the specific features available on the switch (for example the UniFi MAC address restriction feature), bind a Sonos device’s MAC address to the port it will be connected on. Be aware that this feature should permit only the expected source MAC addresses, and that a port carrying traffic from bridged downstream devices does not qualify as a single, non-bridging endpoint. Additionally, MAC binding restricts unapproved source MAC addresses, but does not prevent someone from spoofing an approved MAC address or prevent all forwarding loops. [9]
- **Independent loop protection:** Enable the independent loop detection or loop protection feature if available. Verify it will isolate or shut down the offending port on detecting a loop and that it will work with STP disabled. Leave STP enabled on all other managed-switch ports. [4]
- **Storm control:** If available on the specific switch, configure and monitor broadcast, multicast and unknown unicast rates. Make sure thresholds accommodate normal traffic since you’ll also need to allow Sonos’ multicast traffic (for device detection) and unicast traffic (for content delivery). Storm control won’t eliminate loops but can limit the impact of excessive traffic.
- **Access-port security and monitoring:** Set up access-port settings, limit who has access to certain ports and curtail unnecessary cabling, watch for any unusual changes in MAC addresses, broadcast traffic, port shutdowns, topology changes, etc. Note that not all platforms implement BPDU Guard to work when STP is disabled; make sure to implement BPDU Guard where appropriate on STP-enabled endpoint ports.
- **Change management and rollback:** Document, approve and track your reason for disabling STP, original and changed configurations, your testing results and any issues experienced during and after the change. Also, make sure you have a backup configuration so you can easily re-enable STP and roll back to a previously successful configuration if necessary.

Note that all of these extra controls will not completely negate the risks of disabling STP, as disabling STP could still introduce Layer 2 loops, data storms, etc.

### Alternative STP Configuration

On certain platforms it might be feasible to use legacy STP instead. This might mean that DHCP might take a little bit longer as non-edge ports would take a little while longer to start forwarding. If you do this, make sure to configure manual bridge priorities appropriately to configure the hierarchy accordingly (e.g. 4096 for the core, 8192 for distribution, 12288 for access, …):

- **Main switch:** 4096.
- **Second-level switches:** 8192.
- **Third-level switches:** 12288, and so on.

Set bridge priorities starting from 4096 for the main switch, then 8192 for second-level switches and so on (note: this’s just an example – make sure the lowest priority value belongs to the root switch!). Avoid connecting wired Sonos products to ports that don’t support STP (for example UniFi gateways) especially if there are redundant connections (for example to a second player). Use a dedicated network switch as your network core. [4][8]

## Detailed STP Configuration for Sonos

### Global Settings

- **Spanning tree:** Enabled.
- **STP operation stage:** Enabled (if supported by the switch)
- **BPDUs:** Enable BPDU flooding as recommended by Sonos where the platform provides this setting. Some platforms offer a separate BPDU setting.
- **Default path-cost method:** Short.
- **Bridge priority:** Set 4096 as the bridge priority on your primary STP root. Assign other bridge priorities according to your hierarchical architecture.
- **Hello time:** 2 seconds.
- **Max age:** 20 seconds.
- **Forward delay:** 15 seconds.

### STP Interface Settings (for Sonos-facing ports in the supported legacy setup)

- **Spanning tree:** Enabled.
- **Edge port:** Auto.
- **Root Guard:** Disabled.
- **BPDU Guard:** Disable if the Sonos device will indeed be sending BPDUs.
- **BPDU handling:** Inherit global settings.
- **Path cost:** 10 on ports facing a Sonos device, another value if required by the topology, otherwise use the default path cost.
- **Port priority:** 128.

### Multicast Settings

- **Bridge multicast filtering:** Enabled where appropriate.
- **VLAN ID:** Follows the configuration in your network layout (Example VLAN 1)
- **IPv4/IPv6 forwarding method:** Use the method the vendor recommends for the application and refer to the vendor’s documentation.

These configurations are intended to work around issues experienced during installation of a Sonos control system in an environment where wireless and wired segments coexist and may be legacy in nature. They should not be applied simultaneously with STP being disabled on the same Sonos-facing switch port. We describe a different exception scenario above that has been independently verified.

## Future Considerations and the Sonos Platform

There are many reasons that network engineers are frustrated with Sonos installations, none-the-less one major one being will Sonos S2 include changes to STP? If you are still using SonosNet, the differences in path costs are important. That being said, it is not generally said to be an incompatibility between STP and RSTP.

There has recently been an update (May 27, 2026) to the Sonos app where you can now disable SonosNet at a system level (requires app version 85 or later and the latest system software). Go to Settings > Network > SonosNet to disable the feature. With SonosNet disabled, supported wired products can remain connected via Ethernet while other Sonos products connect directly to the existing Wi-Fi network. Products that do not support SonosNet use Wi-Fi or Ethernet where supported. [5][6]

Disable SonosNet at the system level (Settings > Network > SonosNet) using the Sonos app (version 85 or later system app version and latest system software) instead of changing the switch configuration to avoid the creation of unnecessary paths. It’s still important to check what Ethernet connections each and every Sonos product supports. Disabling SonosNet does not indicate that Sonos’ implementation of STP changed to accommodate it!

## Conclusion

Legacy path-cost values: STP behaves differently in large networks (with multiple levels of switches) than expected. For example, a Fast Ethernet port may have a cost of 10 under the original IEEE calculation while another Fast Ethernet port uses a short path cost of 19. This may result in the selection of an unintended forwarding path. Legacy STP operation can cause slower convergence after a network change, and uncontrolled forwarding loops can cause broadcast storms.

In cases where adjusting STP path costs isn’t possible (like on UniFi gear), RSTP should be enabled on any managed switches installed for Sonos traffic, root switches should be intentionally configured to their own priorities, BPDU’s properly forwarded according to topological rules, and necessary network control traffic allowed. Where possible, SonosNet should only be enabled where necessary and in recent Sonos releases, the ability to disable SonosNet at the system level is now an option providing wireless & wired music playback without the creation of unnecessary network loops.

If you’re told to disable STP on a Sonos-facing switch port to be able to use Sonos with a managed switch, make damned sure you’ve done every other workaround possible first, that you’ve limited this to the specific affected, verified non-bridging endpoint port (not to all edge ports on a switch), you’ve thoroughly tested it, you’re monitoring it like a hawk, you have a rollback plan in place, and that switch isn’t churning up changes in the topology left and right. Edge-port mode is not the same as disabling STP and can be appropriate for multiple genuine endpoint ports. MAC filtering a MAC address to a switch port isn’t enough; you have to actually make sure the Sonos device isn't bridging frames back into the network through an alternate path.

Ultimately, the only real solution to the above issues is to eliminate any redundant bridging paths when they are not needed and implement a form of loop prevention. Universal workarounds should be avoided as they may not be applicable to all scenarios.

## References

- [1] Sonos Support - [Configure STP settings to work with Sonos](https://support.sonos.com/en-us/article/configure-stp-settings-to-work-with-sonos).
- [2] Cisco - [Understand Rapid Spanning Tree Protocol (802.1w)](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/24062-146.html).
- [3] Cisco - [Spanning Tree Commands: short and long path-cost methods](https://www.cisco.com/c/en/us/td/docs/switches/campus-lan-switches-access/Catalyst-1200-and-1300-Switches/cli/C1200-cli/spanning-tree-commands.pdf#page=10).
- [4] Ubiquiti - [Understand and Mitigate Network Loops (STP)](https://help.ui.com/hc/en-us/articles/24292724428311-Understand-and-Mitigate-Network-Loops-STP); [Best Practices for Sonos Devices](https://help.ui.com/hc/en-us/articles/18930473041047-Best-Practices-for-Sonos-Devices)
- [5] Sonos Support - [Choose between a wireless and wired Sonos setup](https://support.sonos.com/en-us/article/choose-between-a-wireless-and-wired-sonos-setup); [In-app SonosNet setting](https://support.sonos.com/en-us/article/in-app-sonosnet-setting-how-to)
- [6] Sonos Support - [Release notes - Sonos app updates](https://support.sonos.com/en-in/article/release-notes-sonos-app-updates), May 27, 2026 release.
- [7] Sonos Support - [Using Sonos with a managed switch](https://support.sonos.com/en-us/article/using-sonos-with-a-managed-switch).
- [8] Ingmar Stein - [How to configure your UniFi network for Sonos](https://github.com/IngmarStein/unifi-sonos-doc), community-maintained reference; [Sonos Community discussion of legacy STP path costs](https://en.community.sonos.com/advanced-setups-229000/will-sonos-s2-support-rstp-or-newer-stp-path-costs-6841084).
- [9] Ubiquiti - [MAC Address Restricting](https://help.ui.com/hc/en-us/articles/18565355579799-MAC-Address-Restricting).
- [10] Ubiquiti - [Optimizing WiFi Connectivity and Reducing Latency](https://help.ui.com/hc/en-us/articles/221029967-Optimizing-WiFi-Connectivity-and-Reducing-Latency).
- [11] Cisco Community - [CCNP Switching, Spanning Tree Protocol, original IEEE 802.1D cost calculation](https://community.cisco.com/sites/default/files/legacy/5/4/8/19845-CCNPSwitching.pdf#page=191).
