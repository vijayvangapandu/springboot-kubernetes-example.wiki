In this wiki, i am going to walk through the steps to setup minikube on macos and deploy a sample springboot application.

Before you start setting your environment, make sure that VT-x/AMD-v virtualization is enabled in BIOS. Run below command to verify this. If you see output, you are good.

```sysctl -a | grep machdep.cpu.features | grep VMX```

## Prerequisite
- Install/Update Homebrew :  https://brew.sh/
  ```brew update```
- virtualbox : Install [Virtualbox](https://www.virtualbox.org/wiki/Downloads)

