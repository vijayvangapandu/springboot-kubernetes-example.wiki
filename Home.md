In this wiki, i am going to walk through the steps to setup minikube on macos and deploy a sample springboot application.

## Prerequisite
#### Make sure that VT-x/AMD-v virtualization is enabled in BIOS
Run below command and if you see output, you're good.

```sysctl -a | grep machdep.cpu.features | grep VMX```

