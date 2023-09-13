![image](https://github.com/FlameSpyro/Capstone-410/assets/70916199/14d6bf2c-916c-49bc-9d6f-88ca3e2ce4db)


***

# Security Onion Analysis

## Features
These are a handful of the features that are provided by Security onion and which ones could be potentially important for an environment setup and what can be setup.

### Packet Capturing
Packet capturing is the process of analyzing packets that are going throughout a network. some of these features include:
* Tracking Network Usage
* Detecting in the case of a Rogue DHCP
* General monitoring of a network and its traffic

### Log management 
The constant gathering and storing information that occurs within a network. Can be used for a monitor in case something is afoot.
* Reporting
* Monitoring
* Analysis 

### Intrusion Detection System (IDS)
Different methods and styles that are used to detect different kinds of attacks such as:
* Honeypots
Decoy trap for an attacker
* Network Intrusion Detection System (NIDS)
Monitors any sort of incoming traffic like a log manager for threats.
* Host-based Intrusion Detection Systems (HIDS)
Monitors the files within a computer system for any potential threats.

### Network Visibility
The idea of being aware of absolutely everything that occurs within your network.
* File extraction
Security Onion provides services Zeek and Suricata
* Packet capture
Services such as Stenographer are provided
Awareness of traffic.

## Devices
The general structure that is going to be used to demonstrate the project. The general divide will be about 1 attacker device and a small enterprise network consisting of multiple devices.

### Attacker
Most likely an Ubuntu machine, the goal is to simply trigger a pop on the security onion interface. Although its an isolated environment it will mostly just be simple triggers and simulations of trying to get into muliple network devices.

### Defender
A small network that will most likely consist of a single vyos vm, a web server, and a basic ubuntu. One machine will be the home base for the Security interface. All devices should be connected and linked aswell.

### Link
https://app.mindmup.com/map/_free/2023/09/ea3e94a0528211ee9e849758bc7dcbed

