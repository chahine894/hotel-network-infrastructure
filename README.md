# Hotel Network Infrastructure

## Project Overview

A simulated hotel network designed using Cisco Packet Tracer to demonstrate practical network engineering skills.

![Network topology](screenshots/network-topology.png)

## Infrastructure

- One Cisco 1941 router
- One Cisco 2960 switch
- Ten guest computers
- Four staff computers
- Two servers
- Three VLANs

## IP Address Plan

| VLAN | Department | Subnet |
|---|---|---|
| 10 | Guests | 192.168.60.0/25 |
| 20 | Staff | 192.168.60.128/26 |
| 30 | Servers | 192.168.60.192/28 |

## Technologies Used

- VLSM subnetting
- VLANs and 802.1Q trunking
- Router-on-a-Stick
- DHCP and DNS
- HTTP and HTML
- Extended ACLs

## Network Security

Guest access to internal staff systems is restricted while permitted DNS and HTTP services remain available.

## Test Results

All eight planned acceptance tests produced their expected results.

## How to Run

Open Hotel_Network.pkt in Cisco Packet Tracer in a simulated environment.

## Learning Objectives

Network engineering, Cisco IOS configuration, troubleshooting and technical documentation.

This is an educational simulation project.
