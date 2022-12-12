# Overview of Data Library Server and VM Layout

The Data Library is a set of Docker containers running on a set of virtual machines hosted in the Cancer Center. The following table is a list of all involve vms and servers under the control of the Cancer Center Sysadmin.

| Hostname | Host Type | Role | Operating System | IP Address | FQDN |
| -------- | --------- | ---- | ---------------- | ---------- | ---- |
| dsco-mgr1 | Virtual | Swarm Manager, Portainer Host | Ubuntu 18.04.6 LTS | 169.230.134.168 | hulao.dsco.ucsf.edu |
| dsco1 | Virtual | Swarm Manager | Ubuntu 18.04.6 LTS | 169.230.134.232 | dsco1.dsco.ucsf.edu |
| dsco2 | Virtual | Swarm Worker Node | Ubuntu 18.04.6 LTS | 169.230.134.140 | dsco2.dsco.ucsf.edu |
| dsco3 | Virtual | Swarm Worker Node | Ubuntu 18.04.6 LTS | 169.230.134.146 | dsco3.dsco.ucsf.edu |
| hulao | Virtual | Swarm Worker Node, Web Traffic Director | Ubuntu 18.04.6 LTS | 169.230.134.192 | hulao.dsco.ucsf.edu |
| medusa | Virtual | Swarm Manager | Ubuntu 18.04.6 LTS | 169.230.134.159 | medusa.dsco.ucsf.edu |
| mtetna-nfs1 | Virtual | NFS Storage for Shared App Cache | Ubuntu 18.04.6 LTS | 169.220.134.231 | mtetna-nfs1.ucsf.edu |
| mte-nfs1 | Physical  | Storage | Centos 7 | 10.10.10.183 | mte-nfs1.ucsf.edu |
| mte-bss1 | Physical  | Storage | Centos 7 | 169.230.134.186 | mte-bss1.ucsf.edu |
| prometheus | Virtual | Swarm Manager | Ubuntu 18.04.6 LTS | 169.230.134.198 | prometheus.dsco.ucsf.edu (cname) |


## Networking

