
**Exercise 4: AI as Learning Amplifier**

***Phase 1: Build Foundation (you first)***

Active reading, self-explanation (close the doc), simple scenario design (5–10 devices) with your justification.

Wireless routing protocols are set of rules that lets routers in a wireless network search , share and update network path while ensuring data efficiency

Basically there are 3 wireless routing protocols

    The proactive,
    The reactive,
    The hybrid protocol

For the smart-city network with 1,000 traffic sensors, 50 smart traffic lights, and 10 emergency vehicles, a hybrid routing system works best. It keeps local areas connected all the time for quick updates while connecting different areas only when needed to save energy and reduce traffic.

The network can use IPv6 addresses to handle all the devices, and MQTT helps send messages quickly and reliably. Sensors gather traffic information and send it to nearby gateways, which help traffic lights adjust automatically, while emergency vehicles get priority routes.

Possible problems include too much data at once, device or gateway failures, security risks, and delays for moving vehicles. Routing protocols use metrics to evaluate what path is best for the packet to take in order to ensure data efficiency.

Using maybe 5 to devices for example , these devices connect primarily using a star topology (Star Topology is a network setup in which each device is connected to a central node called a hub.), where a central point e.g wifi router manages all communication with all the devices using radio waves , the devices uses built in network chips transmit data on certain specified frequencies e.g 2.4 GHz, 5 GHz, or 6 GHz

This network setup is efficient for this scenario since the number of devices are small , each devices are able to effienciently trasmit and recieve data. this setup is highly performant , reliable and easy to scale , troubleshooting becomes easier and manageable

One down side to it is , if the central hub e.g router goes down the entire network goes down also, where as if only 1 node or connection link goes down only that link or node is affected

***Phase 2: Strategic AI Use ***

First, wireless routing protocols are not always used in typical Wi-Fi star networks. In most home or office setups with a central router, devices do not participate in routing at all—they simply associate to an access point. The routing is handled by the router using standard IP routing (often static routes or protocols like OSPF or BGP in larger networks). Proactive, reactive, and hybrid wireless routing protocols (like AODV, DSDV, or ZRP) are mainly used in ad hoc or mesh networks, not simple star Wi-Fi setups. So one edge case is that routing protocols may not even be involved in many common wireless networks.

Second, wireless environments introduce link asymmetry and instability, which wired routing protocols don’t always assume. In wireless, Device A may hear Device B clearly, but B may not hear A due to interference, power levels, or antenna differences. This creates asymmetric links, which can break some routing assumptions. Additionally, wireless links fluctuate due to interference, mobility, weather, or obstacles (walls, metal, people moving). So routes that look optimal based on a metric (like hop count) may degrade seconds later.

Another edge case is the hidden node and exposed node problems. Two devices might both communicate with a central node but not hear each other, causing collisions. This impacts throughput and can affect routing metrics. Wireless routing protocols must sometimes account for link quality (ETX – Expected Transmission Count) instead of just shortest path. A 2-hop path with strong links may outperform a 1-hop weak link.

Scalability is also more complex than it seems. In proactive protocols, every node constantly maintains routing tables, which increases control overhead as the network grows. In reactive protocols, route discovery floods the network, which can cause congestion in large or dense deployments. Hybrid protocols try to balance this, but performance depends heavily on node density and mobility patterns.

Finally, your point about the central hub being a single point of failure is correct—but in mesh wireless networks, route convergence time becomes another edge case. When a node fails, how fast can the network recompute a new route? During convergence, packets may be dropped or looped. Routing loops, stale routes, and broadcast storms are real concerns in dynamic wireless environments.

In summary, the key edge cases you're missing are:

    Routing protocols are often not used in simple star Wi-Fi networks
    Wireless links can be asymmetric and unstable
    Hidden/exposed node problems affect performance
    Control overhead vs scalability tradeoffs
    Route convergence delays and temporary routing loops
    Link quality metrics matter more than hop count

If you'd like, I can also explain how these differences show up in real-world systems like wireless mesh networks or mobile ad hoc networks (MANETs).

***Phase 3: Real Application Design***

-Design a small smart-city network (1,000 IoT sensors, 50 traffic lights, 10 emergency vehicles). Decide protocols, justify choices, list failure points, then refine with AI feedback.

-The Internet of Things (IoT) has been describe as a worldwide network, which interconnects seemly unique objects that are addressable, based on standard protocols for communication, A detail description of some useful application of IoT is below; Smart Energy, Smart Health, Smart Manufacturing etc

***The Architecture ***

The system architecture consists of the interconnection of physical objects and a network connectivity platform that allows the exchange of data generated by the objects where an application layer support the access of data from the objects. The main layers for the architecture are divided into four layers. These are the application layer, service support layer, the network layer and the device layer

***Application and Transport layers ***

In the application and transport layers, a message is send via HTTP over a TCP in the Internet. The HTTP will normally depend on TCP to send and receive data packets in the Internet. However in the case of IoT due to the verbosity and the complex nature of the HTTP, it renders it not suitable to be deployed on constrain devices in a network
The network layer

The network layer in the architecture serves as the platform that it is responsible for connecting the devices in the environment to transmit the data generated by the devices that are accessible at the application layer. Basically the key protocols used in the Internet are IPv4 and IPv6. IPv4 has run out of space and thus the deployment of IPv6 which has a huge address space to cater for the billions of IoT devices. In the Internet TCP/IP is responsible for routing data packets from a source to its destination

***The device layer***

The device layer of the IoT architecture consists of many objects or devices in the IoT environment. The smart objects such sensors/actuators, ZigBee, 6LowPAN are responsible for generating valuable data to be transmitted. The sensor/actuator at the device layer collects the data in the IoT environment and remotely transmits to their neighbors. The smart devices in the IoT that are usually constrained have a challenge for the integration of data. Data integration in different platform are tough and can be supported by using components which are modular interoperable in the IoT

***Managing Traffic congestions:***

Traffic congestion is a huge problem for most developing cities. The use of IoT for managing traffic congestion is of high significance for smart cities. As the population in big cities continuously increases, traffic management becomes a problem. City planners are constantly looking for ways to manage and decongest urban space. There is therefore the need to develop models that can help manage urban space and reduce congestions on roads to ease the movement of people. It is possible in smart cities to employ services that will enable the monitoring and management of traffic congestions in cities using traffic monitors. GPS build in modern vehicles that have sensing capabilities can help in monitoring traffic.This feature will help users in a smart city to monitor the traffic congestion situations on some routes and redirect which alternative routes to take to their destination

-Reference: [Link Text](https://www.iiste.org/Journals/index.php/NCS/article/view/40542/41698)


***AI Refinement***

After evaluating the initial smart-city network design, several refinements were introduced to improve scalability, reliability, and performance. In the original structure, IoT sensors, traffic lights, and emergency vehicles were connected using appropriate routing mechansims, but the resilience and optimization mechanisms were not fully developed. The refined design strengthens the system by introducing predictive monitoring, redundancy, and intelligent traffic management while maintaining energy efficiency for constrained devices.

First, the IoT (Internet of things) sensor layer was improved by optimizing the configuration of RPL. Instead of relying solely on basic hop-count routing, the refined system uses link-quality metrics such as Expected Transmission Count (ETX) to select more stable parent nodes. Additionally, redundant gateway nodes were introduced to prevent mesh partitioning if a primary gateway fails. AI-based monitoring tools continuously analyze battery levels and signal strength to predict sensor failures before they occur. This refinement increases network lifetime and reduces unexpected downtime in the 1,000-node sensor deployment.

Second, the traffic light network was strengthened by optimizing the configuration of OSPF. While OSPF already provides fast convergence, the refined design enables faster hello timers and redundant communication paths (fiber plus wireless backup). AI systems analyze traffic flow data in real time and dynamically adjust signal timing to reduce congestion. This allows the network to move beyond simple connectivity and toward intelligent traffic orchestration, especially during peak hours or public events.

For emergency vehicles, mobility and low latency were further optimized. Although cellular connectivity provides primary communication, reactive routing such as AODV remains available for vehicle-to-vehicle or vehicle-to-infrastructure fallback scenarios. The refinement introduces AI-based route prediction using GPS and congestion data, enabling the system to create “green corridors” by synchronizing traffic lights ahead of approaching ambulances or fire trucks. This reduces response time and improves public safety outcomes.

Finally, system-wide resilience was enhanced by adding intelligent fault detection and cybersecurity monitoring. AI-based anomaly detection monitors unusual routing behavior, traffic spikes, or suspicious access patterns. Redundant data paths and distributed edge processing reduce reliance on a single central control point. These refinements transform the design from a basic interconnected IoT system into a scalable, fault-tolerant, and intelligent smart-city network capable of adapting to real-world operational challenges.

**Reflection: ***

***% human judgment vs. AI contribution***

In my own justification i believe my design is not the best but its okay and would work but it might not scale to millions of devices, whereas the AI contribution and refinements are better compared to my initial setup design

***Could you defend decisions without AI? ***

Yes, I first researched the topic on my own without using AI for my system design. I went through online documents and other resources to understand the concepts before bringing AI into the process.


**What will you still remember in 6 months? ***

After reviewing it, I’ll be able to remember and understand my setup even six months later.

***Did AI make you sharper, or think for you? ***

AI has helped me think more quickly and identify flaws and edge cases in my design. It also gives me alternative perspectives, and suggest improvements.
