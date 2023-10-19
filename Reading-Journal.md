9/3/2023
----
- The decimal system uses 8 digits, or decimal places. Each decimal place is valued to 2 instead of 10, and each decimal increase means the 2 is multiplied. Each decimal place consists of a 1 or a 0, true or false. If a decimal place holds a 1, then the value of it = true. There are 8 digits, and the maximum value that can be represented within this system is 256.
- Hexadecimal system uses numbers 1-9 and then for any numbers past that, letters A-Z. Past that, larger numbers can  be represented by a string of letters and numbers.
- Negative values can be represented in decimal if a computer uses two’s complement encoding. This makes the most significant bit, the one that holds the most value, the sign bit. When the sign bit is 1, its value becomes negative. When it is 0, it is positive.
- The 8 bit system is the base, but there is also 16-bit, 32-bit, 64-bit. A number from a bit system can easily be converted to a system with more digits, with the zero extension. All this means is that 0s are added to the left of the decimal number. 1011 can be converted to 16 bit by adding 12 zeros to the left of it. 

9/11/2023 Chapter 3
-----
- Processor determines power of computer. Also known as CPU, central processing unit. Is apart of the motherboard, executes instructions, performs calculations, and coordinates input/output operations. Processor speed is measured in gigahertz (GHz), a measurement of cycles per second. 1 Hertz= 1 Cycle.
- Buses are electronic lines used to move 1s and 0s. Lines inside CPU are internal data bus, or system bus. For CPU to communicate with devices outside of itself, an external data bus is used. Most nowadays use 64-bit and 128-bit processors.
- ALU unit- does all calculations and comparison logic for the computer.
- Cache memory is a fast type of memory. RAM is separate from cache, holds more memory, and is slightly slower. L1 cache is integrated into the processor, L2 cache is in processor packaging, but not part of CPU, and L3 cache is usually in more powerful processors and can be located in CPU housing or motherboard.
- Clocking- motherboard generates clock signal used to control transfer of data to and from processor. Can be represented as a sine wave. Current tech allows data to be sent through 4 times for every clock cycle.
- GPU- graphics processing unit. Used for visual performance. Computer system can have more than one GPU. AMD provides info on computer cores; each CPU or GPU adds another computer core to the count.
- CPU cooling methods: heat sink- a block of metal bars attached to top of processor or other motherboard components, provides an open space for head to go through before being blown out by fans. fans- can be attached to processor, beside processor, and in the case. thermal paste/thermal pad- paste is applied to top of processor before heat sink is attached. thermal pad provides uniform heat dispersion. liquid cooling- liquid is circulated through system, including heat sink, liquid is heated by processor and brought to back of system, converted to heat, and released outside case. phase change cooling- expensive technique similar to refrigerator; gas converted to liquid and back to gas. heat pipe- metal tube to transfer heat away from a component. passive cooling- cooling with no fans. heat sink without fan known as passive heat sink.
- Chipsets- principal chips on motherboard, work in conjunction with processor. Control certain features, such as max amount of motherboard memory, type of ram chips, motherboard's capacity for more than one CPU. Is a square integrated circuit and looks similar to processor, normally cannot be seen as it is soldered to motherboard and covered by heat sink. To find chipset, look at motherboard documentation for diagram.

9/18/23 Memory
----
- two main types of memory: RAM (Random Access Memory) and ROM (read-only memory)
- ROM- cannot be changed, nonvolatile (data stays when power is removed). found on adapters
- two major types of RAM: 
- dynamic ram (DRAM), slower than SRAM, less expensive. 1s and 0s within DRAM chip must be periodically rewritten to the memory chip through process of refreshing. refreshing happens while other processes occur, making it slower than the SRAM 
- static ram (SRAM), aka cache memory. holds most frequently used data for quick access.
- planning the memory installation- determine supported features, determine how much memory is needed, determine how many of each memory module is needed, research prices
- chipset determines ram capacity

9/23/23 Storage
----
Storage devices overview: 
- Examples of computer storage include optical media, flash media, and magnetic media such as hard drives
- they store data such as photos, PDFs, movies, documents, and spreadsheets
- data can be stored in "the cloud", which means it is stored through the internet on large servers

Hard Drive Overview:
- internal hard drives are in every computer, and external drives are such as USB and Flash drives which can be connected to the computer
- a hard drive can be placed in an external enclosure which can include a cooling fan/dust filter, and can be attached to a computer port

SSD Overview:
- SSD- storage device that uses DRAM (older ones) or nonvolatile flash memory (newer ones). are much more expensive than hard drives
- has no moving parts, therefore much less hard drive failure
- low-heat production, reliable, quiet, secure, long-lasting, fast
- installed in computers as internal and external units
- writes data by doing erase operation, moving data to other location, and writing info to memory
- write amplification- minimum amount of memory storage space affected by write request
- wear leveling- erases and writes data using all memory blocks instead of same memory blocks repeatedly
- SSD uses NAND structure- 1 bit indicates no data stored in particular location
- hybrid SSD/solid-state hybrid drive (SSHD)- combines hard drive and SSD. lower cost than regular SSD

Hard Drive Interfaces Overview:
- interface- set of rules for operation
- integrated drive electronics (IDE)- also known as AT Attachment(ATA) or Enhanced IDE (EIDE). most common hard drive interface in home and office computers
- Small Computer System Interface (SCSI)- most common in network servers
- both IDE and SCSI have a serial architecture. ATA device is known as Serial ATA (SATA) and SCSI serial device is known as Serial Attached SCSI (SAS) device
- SATA in laptops is replaced by M.2 connector to allow attaching modules of varying sizes

Hard Drive Preparation Overview:
- cluster- the smallest amount of space reserved for one file, made up of a specific number of sectors
- sector- the smallest amount of storage space on a disk or platter, holding 512 bytes of data
- cylinder- on a stack of hard drive platters, the same numbered concentric tracks of all platters

Fault Tolerance:
- drive array- the use of two or more hard drives configured for speed, redundancy, or both
- redundant array of independent disks (RAID)- allows reading and writing to multiple hard drives
- software RAID is configured through Windows or software provided by RAID manufacturer. can be implemented with flash cache modules (FCM) and traditional mechanical drive

RAID levels
- 0: disk stripping- data alternately written on tow or more hard drives. does not protect data when hard drive fails. fastest read and write performance
- 1: aka disk mirroring or disk duplexing. protects against hard drive failure. uses two or more hard drives and disk controller. same data is written to 2 drives, if one drive fails system continues to work. disk duplexing is similar except 2 controllers are used. slightly degraded performance
- 0+1: aka RAID 01. striped set and mirrored set combined. four hard drives minimum, even number of disks. creates second striped set to mirror primary striped set of disks. reads from drive quickly, writes slightly slower
- 1+0: aka RAID 10 mirrored set and striped set combined. four hard drives minimum. has a striped set from set of mirrored drives. reads from drive quickly, writes slightly slower
- 5: writes data to 3 or more hard drives. include parity info with data, if drive fails, data can be rebuilt from other two drives' info. reads and writes quickly

10/19/23 Networking
----


Networking Overview-
- Personal Area Network (PAN): Personal devices; keyboard, mouse, TV, cell phone, etc.
- Local Area Network (LAN): A group of devices that share resources in a single area. ex. ethernet.
- Metropolitan Area Network (MAN): Connectivity between sites in the same city. Connects between multiple LANs, uses either wireless or fiber optic cable.
- Wide Area Network (WAN): Communication between LANs on a geographic scale. ex. two locations with connectivity that are part of a company network
- Wireless LAN (WLAN): Wireless network consisting of an access point and some wireless devices eg. laptops, tablets. Can be short range, like Bluetooth, or wider coverage like a wireless network for a home or business. Wireless bridges can connect devices between buildings
- Wireless WAN (WWAN): Wireless connectivity for a larger geographic area, uses mix of tech such as cellular of WiMAX

Network Topologies-
- Types- Star, Extended Star, Hierarchical, Ring, Bus, Mesh
- Ethernet is the most common type of LAN, and is most often wired in a star.

The OSI Model-
- Open Systems Interconnect, developed by International Organization for Standardization (ISO). 
- 7 layers, Physical, Data Link, Network, Transport, Session, Presentation, Application
- Each layer adds information to data being sent across a network on the way down the model, then each is removed for each layer going back up the model

The TCP/IP Model-
- network protocol- a data communication language
- Transmission Control Protocol (TCP) /Internet Protocol (IP)
- 4 layers, Network Access (replaces layers 1-2 of the OSI), Internet (layer 3 on OSI), Transport (4), and Application (5-7)
- Internet Layer includes devices like routers, and network includes switches, wireless bridges, hubs, cables, and connectors

Network Addressing-
- MAC address (OSI layer 2) is a 48 bit translated into hexadecimal- first 24 bits represent manufacturer
- IP address (OSI layer 3). IPv6, and IPv4 which is the most common and is 32 bits, in dotted decimal notation
- IPv4 has 5 class groups, A-E. A, B, and C are used by network devices, D are used for multicasting, and E are for experimentation. Can determine class group by first octet (number) of IP address. A (0-127), B (128-191), C (192-223).

More IPv4 Addressing-
- two parts of Ip address: network and host. Network number represents which network the computer is on. Host address represents the specific computer on the network
- the number of network bits depends on the class. Class A: one octet(8 bits). Class B: two octets(16 bits). Class C: three octets(24 bits). The remaining bits are the host address.
- the subnet mask is a number that a computer used to determine which part of the IP is the network and which is the host. Class A has the subnet mask 255.0.0.0, Class B is 255.255.0.0, and Class C is 255.255.255.0

Questions:
1) How would you classify Champlain's network (for example, is it a PAN, LAN, or WAN)? Justify your answer.

Champlain uses a LAN, because all of the computers are on different networks depending on the building but are connected altogether and can ping each other.

2) Between the OSI and TCP/IP Model, which one seems more useful for describing networks? Justify your answer.

I think the OSI is easier to understand for learning purposes and for beginners because it divides the different parts of a protocol in more detail, but I think the TCP/IP is better for professional use as it is simplified into 4 parts.

3) Suppose Champlain College was given a Class A network ID for its network (i.e., it had 2^24 addresses to assign to computers).  Give one reason why this would be a good thing, and one reason why this might be a bad thing.

A Class A ID would be useful if Champlain had a massive amount of computers it needed addresses for and would provide high connectivity, but Class A provides over 16 million addresses which would be very unnecessary for Champlain.

4) Suppose a colleague came to you and said that they could not connect to a website. How might you use some or all of the network tools from this chapter to diagnose the problem?
