# Minecraft Server Architecture (DDoS-Resilient Network Design)

> A low-cost, home-hosted server architecture focused on maintaining availability under DDoS attacks.

## Overview

This project documents the design and operation of a self-hosted Minecraft server, used as a real-world case to explore:

- Network architecture design  
- DDoS mitigation strategies  
- System reliability under attack  

Although the application is a game server, the primary focus is on infrastructure and network design.

The system supports around 30 concurrent players on a home machine.

---

## Problem Context

In the Minecraft server environment, player conflicts can lead to targeted DDoS attacks, especially during high-activity periods like holidays.

Running a server from a home network introduces additional risks:

- Exposure of real IP address  
- Limited bandwidth and hardware resources  
- High vulnerability to direct attacks  

---

## Design Approach

Instead of trying to block attacks entirely, the system is designed to:

- Shift the attack surface away from the home network  
- Absorb traffic at higher-bandwidth external nodes  
- Maintain service availability even under attack  

This follows a practical approach:  
**accept attacks as inevitable, and minimize their impact**

---

## Architecture
<pre>
Players → Proxy Layer → Proxy Layer → Home Server  
                     ↑  
                DDoS absorbed here  
</pre>
- Multi-layer proxy structure to hide real IP  
- Traffic is filtered and redirected before reaching the main server  
- External nodes handle most of the attack traffic  

---

## Result

- Stable operation with ~30 concurrent players  
- Under DDoS: increased latency but service remains online  
- Significantly reduced risk to home network  

---

## Key Insight

This project demonstrates that:

> With proper architecture design, even a low-cost home setup can achieve reasonable resilience against real-world attacks.
