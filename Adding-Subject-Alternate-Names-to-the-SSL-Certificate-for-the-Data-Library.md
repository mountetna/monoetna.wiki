# Adding SANs to our SSL Certificate

## Overview

In the Data Library application the hulao.dsco.ucsf.edu host acts as the traffic director / load balancers. It resolves all incoming URLs and sends the traffic to the appropriate docker container on the appropriate host. The docker container on hulao that does all this is known as "edge-apache". From time to time, functionality is added to the library by the engineering team that requires a separate URL and therefore a new SAN on our SSL certificate. Each time we add a SAN, we are actually requesting a new SSL certificate with a complete list of our SANs. The main URL for this certificate is `hulao.dsco.ucsf.edu`

### Edit the CSR configuration file & create a CSR

The below steps are done by the root user. The ansible account has sudo.

We keep the CSR config file ob hulao in `/root/MultiSanCsrs/san.cnf`:
```
[req]
distinguished_name = req_distinguished_name
req_extensions = v3_req
prompt = no
[req_distinguished_name]
C = US
ST = California
L = San Francisco
O = UCSF
OU = DSCO
CN = hulao.dsco.ucsf.edu
[v3_req]
keyUsage = keyEncipherment, dataEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names
[alt_names]
DNS.1 = hulao.dsco.ucsf.edu
DNS.2 = janus-stage.dsco.ucsf.edu
DNS.3 = magma-stage.dsco.ucsf.edu
DNS.4 = metis-stage.dsco.ucsf.edu
DNS.5 = polyphemus-stage.dsco.ucsf.edu
DNS.6 = timur-stage.dsco.ucsf.edu
DNS.7 = vulcan-stage.dsco.ucsf.edu
DNS.8 = airflow.dsco.ucsf.edu
DNS.9 = grafana.dsco.ucsf.edu
DNS.10 = janus.ucsf.edu
DNS.11 = magma.ucsf.edu
DNS.12 = metis.ucsf.edu
DNS.13 = polyphemus.ucsf.edu
DNS.14 = portainer.dsco.ucsf.edu
DNS.15 = prometheus.dsco.ucsf.edu
DNS.16 = timur.ucsf.edu
DNS.17 = vulcan.ucsf.edu
DNS.18 = gnomon.ucsf.edu
```

1. Edit the above file and append a line with the new SAN. in the above example this would be `DNS.19 = mynewname.ucsf.edu`
2. Now, create a new CSR using the existing host key:

`openssl req -new -out hulao.dsco.ucsf.edu.csr -nodes -sha256 -key /etc/ssl/hulao/hulao-multi-san.key -config san.cnf`

3. Check the new CSR file using this URL: https://sectigostore.com/ssl-tools/csr-decoder.php IT Security uses this to check that CSRs are valid.

### Issue a Request to IT Security

1. Go to https://ucsf.service-now.com/ucsfit?id=ucsf_index
2. Click on "Request Specific Services".
3. Click the IT Security Link
4. Click the TLS Certificate Request (New or Renew) link
5. Fill out this form with the following details:

| Form Field | Value |
| ---------- | ----- |
| Type of Certificate | Multi-Domain |
| Email addresses that will receive certificate notifications | cc-root@ucsf.edu |
| Server or Load Balancer IP/Network address(es) | 169.230.134.193 * |
| FQDN: Fully Qualified Domain Name (Primary DNS name) | hulao.dsco.ucsf.edu |
| Provide the list of all Fully Qualified Domain Names that need to be included in the certificate. | Enter a comma separated list of the SANs from our san.cnf file |
| Is this internet facing? | Usually YES for the Library app |
| Functional URL for website | https://hulao.dsco.ucsf.edu |
| Configuration Items | Pick hulao from the search list of CMDB records |
| Certificate Signing Request (CSR): Paste a copy of the Certificate Signing Request (CSR) | Paste in the contents of the CSR from the last step |

6. Submit this form.
7. IT Security will scan hulao with Tenable and send a report of stuff to fix.
8. Almost always, the fix is to run an `apt upgrade`.
9. Report to IT Security that the vulnerabilities are fixed.
10. IT Sec will send an email with the new certificate.

### Install new certificate

Since we used the hostkey from /etc/ssl, we can just copy the new certificate to `/etc/ssl/hulao` and restart the edge-apache container.

### Restart the edge-apache container

Note that restarting this container will cause a very brief service interruption. When possible, we prefer to warn our users that this will happen or schedule the restart when engineers are available to respond to any unexpected side effects.

#### Using Portainer

Under the `edge` stack, you can manually force an update to the `edge_edge-apache` service, or just update the entire stack. This should restart Apache and pick up the new certs, as long as they are named exactly the same as the previous certs.

#### Using Docker CLI

Logging into one of the manager nodes as a sudo user (medusa, prometheus, dsco-mgr1, dsco1), you can run a command like `docker service update -f edge_edge-apache` to restart the Apache container.