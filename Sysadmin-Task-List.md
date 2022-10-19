- [ ] Storage server deployment. 
  - [ ] Saurabh to finish cleaning up `/data3`.
  - [ ] Downtime -- storage servers swapped.
  - [ ] Wipe old BeeGFS server.
  - [ ] Set up `rsync` server.
    - [ ] Make sure `/cache` is also backed up via `rsync`
  - [ ] Set up new tape backup.
  - [ ] Set up new cloud backup (Azure via IT).
  - [ ] Erase old cloud backup.
- [ ] Compute node deployment to C4. Depends on supply chain / buyer.
  - [ ] Update ship-to address when PO gets executed.
  - [ ] Decommission `n20` -- do we want to do something with it?
- [ ] New VMWare server. Replaces current servers (too old to be updated). Could be faster CPUs, more RAM, and get hulao redundancy.
  - [ ] Requires new network switches to get Swarm private network. Waiting on Super Micro.
- [ ] Add gnomon.ucsf.edu to our SSL cert


Things for us to know:
* Have to renew VMWare licenses every year -- like $200, but hard to tie to a PO. Used CC and got reimbursed.
* Could submit Slurm jobs from worker nodes (would need configuration)
