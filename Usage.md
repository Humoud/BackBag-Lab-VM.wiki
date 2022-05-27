# Requirements

- Virtualbox
  1. Install: `vagrant plugin install vagrant-vbguest`
  2. For a better experience install the [Oracle VM VirtualBox Extension Pack](https://www.virtualbox.org/wiki/Downloads) (_optional_) 
- VMware Workstation (Windows only)
- Vagrant [download here](https://www.vagrantup.com/docs/installation)

***

## Windows
Both VirtualBox and VMWare Workstation are supported.

For VMWare Workstation:
- Install vagrant plugin: [vagrant-vmware-desktop](https://www.vagrantup.com/docs/providers/vmware/installation)

## MacOS
Only VirtualBox is supported on macOS. [Vagrant](https://www.vagrantup.com/docs/providers/vmware/known-issues) mentioned the following issue with VMware Fusion:

```
"Starting with the Big Sur release VMware Fusion is no longer able to create network devices with custom subnet and mask settings to attach to guests. This means custom IP addresses are not valid when creating a private network."
```

## Linux
Didn't run a test on Linux but VirtualBox **should** work. If you face any problems feel free to open up an issue.

***

# Installation
First, clone the repo or download it.

```
git clone https://github.com/Humoud/BackBag-Lab-VM.git
cd BackBag-Lab-VM
```

Now, you are expected to do the following:
1. Select which VMs you work to create
2. Select the configuration for those VMs
3. Select which tools those VMs should have

