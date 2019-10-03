# vcsim Features

Interacting with vcsim using the vSphere SOAP and REST APIs covers the majority
of use cases.  In this document we cover additional features that are specific
to vcsim.

## Authentication

By default, vcsim allows any non-empty **username** and **password** for
authentication via the `SessionManager.Login()` method.  To require a specific
combination:

``` console
% vcsim -username root -password my-password
export GOVC_URL=https://root:my-password@127.0.0.1:8989/sdk GOVC_SIM_PID=22732
```

[Go example](https://godoc.org/github.com/vmware/govmomi/simulator#example-package--UsernamePasswordLogin)

## Injecting Virtual Machine properties

Certain VirtualMachine properties cannot be modified using API methods in a real
vCenter environment.  For example, the **VirtualMachine.Guest** field is
populated by data from vmware-tools rather than the API.  Such fields can be
populated in vcsim using **VirtualMachineConfigSpec.ExtraConfig** entries with a
**SET.** prefix.

``` console
% govc vm.change -vm DC0_H0_VM0 -e SET.guest.ipAddress=10.0.0.42 -e SET.guest.hostName=fourtytwo

% govc object.collect -s vm/DC0_H0_VM0 guest.ipAddress guest.hostName
10.0.0.42
fourtytwo

% govc vm.ip DC0_H0_VM0
10.0.0.42
```

[Go example](https://godoc.org/github.com/vmware/govmomi/simulator#example-package--SetVirtualMachineProperties)

## Containers as VMs

For the use case of VirtualMachine interaction outside of the API, a container
can be tied to the lifecycle of a vcsim VM.  The VM **guest** field is populated
with the container's IP address and MAC address.  And VirtualMachine lifecycle
methods are mapped to the container:

| VM State   | VM Method | Docker command |
|------------|-----------|----------------|
| poweredOff | PowerOn   | start          |
| suspended  | PowerOn   | unpause        |
| poweredOn  | PowerOff  | stop           |
| poweredOn  | Suspend   | pause          |
| poweredOn  | Reset     | stop ; start   |
| poweredOff | Destroy   | rm -f          |

To use this feature, add a **RUN.container** key to the
**VirtualMachineConfigSpec.ExtraConfig** field, with a value of the args to pass
to **docker run**.  If there is more than 1 argument, the list must be json
encoded.

Example:

``` console
% govc vm.power -off DC0_H0_VM0
Powering off VirtualMachine:vm-53... OK

% govc vm.change -vm DC0_H0_VM0 -e RUN.container=nginx

% govc vm.power -on DC0_H0_VM0
Powering on VirtualMachine:vm-53... OK

% docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' DC0_H0_VM0
172.17.0.2

% govc vm.ip DC0_H0_VM0
172.17.0.2

% curl -s http://172.17.0.2 | grep title
<title>Welcome to nginx!</title>

% docker inspect -f '{{.State.Status}}' DC0_H0_VM0
running

% govc vm.power -off DC0_H0_VM0
Powering off VirtualMachine:vm-53... OK

% docker inspect -f '{{.State.Status}}' DC0_H0_VM0
exited

% govc vm.destroy DC0_H0_VM0

% docker inspect -f '{{.State.Status}}' DC0_H0_VM0
Error: No such object: DC0_H0_VM0
```

[Go example](https://godoc.org/github.com/vmware/govmomi/simulator#example-package--RunContainer)

## Record and Replay

TODO

