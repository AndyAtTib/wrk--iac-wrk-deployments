Background
- envs: dev, stage and prod (dv, sg, pd)
- WAF: not on dv, only on sg/pd
- WAF: requirement: the WAF forwards the visitor's `Host` header to the origin and does not rewrite it to a different hostname (if it does then http redirects will break), and accepts a mismatched certificate.
- In public DNS, INTERNAL is a DNS record; it is set as the origin server address (as a DNS name) in the WAF frontend for the hostname EXTERNAL.
- ACME cert issuance for EXTERNAL: can on dv, but not sg/pd, so we do not have a cert available for EXTERNAL on sg/pd (we do not manage the WAF or cert management for it)
- requests to host INTERNAL must respond with its name in the CERT
- requests to host EXTERNAL must respond with: EXTERNAL on dv; CERT_DEFAULT on sg/pd
- EXTERNAL on dv (no WAF) is a public DNS CNAME ultimately to the LB fe1 dest record
- mvc service is a cses service and has a wcf role on its own subnet
- redis will have a public DNS hostname which is a CNAME to the LB fe2 dest record
- mvc service is the only client of INTERNAL, other than the WAF (which uses the fe1 pip for routing but the EXTERNAL hostname for the http Host), therefore nsg-based pinholes on fe1 for WAF only (and scanners) will work.
- ACME_CHALLENGE DNS zone is dedicated for use by the new c-cirrus-docker-vm deployments.

Migrations (INTERNAL and EXTERNAL are DNS CNAMEs that point to dest DNS records either directly or via a CNAME chain):

1. Currently INTERNAL and EXTERNAL are hosted on another docker stack VM on the same IP address. We are migrating from that VM to one deployed by this deployment manifest folder. In this step we create the public and private INTERNAL_SWITCH records, both pointing at the old docker host, make INTERNAL a CNAME to the public INTERNAL_SWITCH record, then link the cses vnet to the private DNS zone for INTERNAL_SWITCH_DOMAIN.
2. In the first migration phase we will update the public DNS version of INTERNAL via the public DNS INTERNAL_SWITCH record, and so EXTERNAL (either via CNAME or as the origin server for EXTERNAL on the WAF), to point at the fe1 dest record. We will update the private DNS INTERNAL_SWITCH record through the zone linked to the cses vnet so it points INTERNAL at fe3.
3. In the second migration phase ("cutover" to final design), we will update the private DNS so it points INTERNAL at the ILB instead.

Design outcomes (after the cutover and its clean up: fe3 removed)

These outcomes are expected for http requests as
- INTERNAL is only directly usable as a Host by private vnet clients, and those clients should only use that Host
- EXTERNAL is only directly usable as a Host by public clients, and those clients should only use that Host
Therefore:
- if fe1 receives an http Host=EXTERNAL request, content is served; otherwise a 404 is served
- if the ILB receives an http Host=INTERNAL request, content is served; otherwise a 404 is served
- INTERNAL is served for content only on the ILB ports. The nsg admits only the mvc wcf-role subnet to the ILB; the private DNS zone only directs clients there.
- EXTERNAL is not useable by vnets linked to the private DNS zone that directs INTERNAL at the ILB, when not fronted by the WAF.
Between migration step 2 and the cutover the same holds with fe3 in place of the ILB, except that the mvc service is a private vnet client by DNS only: it reaches fe3 from its public ip (nsg: mvc pip only).

Constraints:
- Public DNS: hostname INTERNAL MUST be a CNAME ultimately to the LB fe1 dest record - the WAF uses it to use fe1 as the origin server for EXTERNAL
- Private DNS: in migration step 1, cses vnet must be linked to the private DNS zone for INTERNAL_SWITCH_DOMAIN once the step 1 records in it are set up.

Assumptions:
- CNAME chains that have an interim private CNAME or final A record, in a zone linked to a vnet, can be used to redirect clients on that VNET per the private DNS record rather than the public version of that same record.

Glossary:
- dest (DNS) record - the A record that is created for a public or internal IP address for a load balancer frontend, ngw, VM or other.

Network route differentiation using ports to support NSG rules that can be different per frontend. For the standard external ports (http/https on 80/443), each frontend PATs to port pairs that are unique across all LB/ILBs.

LB
- fe1 (w1): 80,443 -> 81,941
- fe2 (w2): 80,443 -> 82,942; some port -> 22 (ssh); some port -> redis port (redis over tls)
- fe3 (w3): 80,443 -> 83,943
N.B. fe3 will be removed after the cutover, during clean up.

ILB
- fe1: 80,443 -> 80,443
N.B. Only INTERNAL will be served via the ILB, when it is redirected via the ILB using the private DNS.

Setup
- LB fe1 (w1) serves http/s for one hostname, EXTERNAL.
- LB fe2 (w2) serves other hosts and services: http/s for traefik dash on 80,443 externally; ssh on the ssh translated port; redis on a translated port.
- LB fe3 (w3) serves http/s for one hostname, INTERNAL.
- ILB serves http/s for one hostname, INTERNAL.

nsg rules
- w1 - 81,941, pinholes (nsg, all envs: waf, scanners)
- w2 - 82,942, traefik - admins only
- w2 - some port -> 22, ssh, admins only, opened on demand, on some external port
- w2 - some port -> redis port, redis over tls, admins only, opened on demand, on some external port
- w3 - 83,943, pinhole (nsg, all envs, mvc pip, but only before cutover to ILB on private networking)
- ILB - 80,443 - peered mvc service wcf-role subnet only

traefik
- serves Host EXTERNAL for ports 81,941, with cert for HOSTNAME_CIRRUS_EXTERNAL_CERT_CN (fe1)
- serves Host traefik dashboard for ports 82,942, with cert for HOSTNAME_CIRRUS_LB_SWARM (fe2)
- serves tls-protected redis (when enabled) for redis port, with cert for HOSTNAME_CIRRUS_REDIS (fe2)
- serves Host INTERNAL for ports 83,943, with cert for INTERNAL (fe3)
- serves Host INTERNAL for ports 80,443, with cert for INTERNAL (ILB)

DNS zones:
- INTERNAL_DOMAIN holds a record for INTERNAL. We may create subzones for each `<env>` or just create records that are named `<name>.<env>`, either should work.
- INTERNAL_SWITCH_DOMAIN (name = `switch.INTERNAL_DOMAIN`) holds switching records, that direct front end CNAMEs to dest records.
- EXTERNAL_DOMAIN holds a record for EXTERNAL, and is out of our control
- ACME_CHALLENGE is where dnschallenge authorisation is done.

DNS records:
(created by the c-cirrus-docker-vm root module deployment)
- Public DNS: fe1 dest record = `fe1.<env>.INTERNAL_DOMAIN.`
- Public DNS: fe2 dest record = `fe2.<env>.INTERNAL_DOMAIN.`
- Public DNS: fe3 dest record = `fe3.<env>.INTERNAL_DOMAIN.`
- Private DNS (zone INTERNAL_SWITCH_DOMAIN): ILB dest record = `ilb.<env>.INTERNAL_SWITCH_DOMAIN.`, not in INTERNAL_DOMAIN
(managed by other dns zone root module deployments)
- Public DNS: INTERNAL_SWITCH is a CNAME record for `<internal host>.<env>.INTERNAL_SWITCH_DOMAIN.` to the old docker host in migration step 1.
- Public DNS: INTERNAL_SWITCH is a CNAME record for `<internal host>.<env>.INTERNAL_SWITCH_DOMAIN.` to `fe1.<env>.INTERNAL_DOMAIN.` as of migration step 2.
- Public DNS: INTERNAL is a CNAME record for `<internal host>.INTERNAL_DOMAIN.` to `<internal host>.<env>.INTERNAL_SWITCH_DOMAIN.`
- Public DNS: EXTERNAL is a CNAME to INTERNAL when no WAF is used, otherwise it points at the WAF.
- Public DNS: HOSTNAME_CIRRUS_LB_SWARM is a CNAME record for `<traefik host>.INTERNAL_DOMAIN` to `fe2.<env>.INTERNAL_DOMAIN.`
- Public DNS: HOSTNAME_CIRRUS_REDIS is a CNAME record for `<redis host>.INTERNAL_DOMAIN` to `fe2.<env>.INTERNAL_DOMAIN.`
- Private DNS (zone INTERNAL_SWITCH_DOMAIN): INTERNAL_SWITCH points to the old docker host in migration step 1
- Private DNS (zone INTERNAL_SWITCH_DOMAIN): INTERNAL_SWITCH points to `fe3.<env>.INTERNAL_DOMAIN.` as of migration step 2
- Private DNS (zone INTERNAL_SWITCH_DOMAIN): INTERNAL_SWITCH points to `ilb.<env>.INTERNAL_SWITCH_DOMAIN.` after cutover

ACME:
- we control `_acme-challenge` records for all zones other than the zone name for EXTERNAL
- we can assume we have `_acme-challenge` records where needed for EXTERNAL hosts (i.e. where WAF is not implemented).
- all `_acme-challenge` records are CNAMES to the ACME_CHALLENGE zone
