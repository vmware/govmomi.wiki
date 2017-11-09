# govmomi

A Go library for interacting with VMware vSphere APIs (ESXi and/or vCenter).

## [Contributing to govmomi](../blob/master/CONTRIBUTING.md)

We have a CLA that needs to be signed before we can accept contributions.  If you haven't signed it yet, an automated message from @vmwclabot will provide a link for you when you open a PR.

## Screenshots

### tasks

The govc [tasks -f](../blob/master/govc/USAGE.md#tasks) command with [Emacs](../blob/master/govc/emacs) while running
[create-cluster.sh](../blob/master/scripts/vcsa/create-cluster.sh)

![tasks](files/govc-tasks.gif)

### metrics

The various govc [metric](../blob/master/govc/USAGE.md#metricinfo) commands driven by
Emacs [govc-metric-mode](../blob/master/govc/emacs#govc-metric-mode).

![metrics](files/govc-metrics.gif)

### object.collect

The [object.collect](../blob/master/govc/USAGE.md#objectcollect) command driven by
[govc-object-mode](../blob/master/govc/emacs#govc-object-mode), makes for a [MOB][mob] within Emacs.

![mob](files/govc-mob.gif)

[mob]:https://pubs.vmware.com/vsphere-50/index.jsp#com.vmware.wssdk.pg.doc_50/PG_ChB_Using_MOB.20.2.html#994699
