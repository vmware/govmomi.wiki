Notes about test environments.

### Nested ESXi on VSAN datastore

See http://www.virtuallyghetto.com/2013/11/how-to-run-nested-esxi-on-top-of-vsan.html

Make sure the hosts in the cluster are set to fake SCSI reservations:

```
govc host.esxcli -host=cluster1/some-host-01* system settings advanced set -o /VSAN/FakeSCSIReservations -i 1
```