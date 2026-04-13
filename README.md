# Galera Cluster - Distributed Database System

## Overview  
This project focuses on building and analyzing a high-availability distributed database system using Galera Cluster. It demonstrates how synchronous multi-master replication can be used to ensure data consistency, fault tolerance, and scalability across multiple nodes.

The system simulates a real-world clustered database environment with automated failover and load balancing capabilities.

## Background  
Galera Cluster is a synchronous multi-master replication solution that allows transactions to be committed across all nodes simultaneously. As described in the project materials :contentReference[oaicite:0]{index=0}, it ensures high availability, no data loss, and up-to-date data across all servers.

The system uses ClusterControl for cluster management and ProxySQL for load balancing.

## Features  
- Multi-master database replication  
- High availability with automatic failover  
- Synchronous data consistency across nodes  
- Load balancing using ProxySQL  
- Node monitoring and cluster management via ClusterControl  

## System Architecture  
The system consists of:
- 3 database nodes (Galera cluster)  
- 1 cluster management node (ClusterControl)  
- 1 load balancer (ProxySQL)  

The architecture (shown in the project diagram on page 6 connects all nodes to ensure replication, monitoring, and request distribution.

## Implementation  
- Deployed on multiple Ubuntu-based hosts  
- Configured Galera Cluster for synchronous replication  
- Integrated ClusterControl for monitoring and management  
- Implemented ProxySQL for load balancing across nodes  
- Tested on both virtual machines and physical machines  

## Key Scenarios Tested  
- Node failure and automatic recovery (failover)  
- Data synchronization across multiple nodes  
- Load balancing of database requests  
- Cluster stability under different conditions  

## Tech Stack  
- Database: MariaDB (Galera Cluster)  
- Cluster Management: ClusterControl  
- Load Balancer: ProxySQL  
- OS: Ubuntu Linux  

## Purpose  
The objective of this project is to understand distributed database systems, focusing on high availability, replication strategies, and system reliability in clustered environments.

## Getting Started  

### Prerequisites  
- Ubuntu/Linux environment  
- Multiple nodes (VMs or physical machines)  
- MariaDB with Galera support  
- ClusterControl installed  

### Basic Setup  
1. Install MariaDB with Galera on all nodes  
2. Configure cluster settings (wsrep configuration)  
3. Set up ClusterControl for monitoring  
4. Configure ProxySQL for load balancing  
5. Start cluster and verify node synchronization  

## Challenges  
- Network configuration and connectivity issues  
- Resource limitations on machines (RAM/CPU)  
- Authentication and remote access setup  

(These challenges are noted in the project discussion, page 9)

## Conclusion  
This project demonstrates how Galera Cluster can be used to build a reliable and scalable distributed database system. It highlights the importance of replication, failover mechanisms, and load balancing in maintaining system availability and performance.
