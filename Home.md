In this wiki, i am going to walk through the steps to setup minikube on macos and deploy a sample springboot application.

Before you start setting your environment, make sure that VT-x/AMD-v virtualization is enabled in BIOS. Run below command to verify this. If you see output, you are good.

```sysctl -a | grep machdep.cpu.features | grep VMX```

## Prerequisite
- Install/Update [Homebrew](https://brew.sh/):  ```brew update```
- virtualbox: Install [Virtualbox](https://www.virtualbox.org/wiki/Downloads) : ``` brew cask install virtualbox ```
- docker: Install [Docker](https://www.docker.com/) for mac using ``` brew cask install docker ```
- minikube: Install [minikube](https://github.com/kubernetes/minikube) using ``` brew cask install minikube ```
- kubectl: Configure [kubectl](https://kubernetes.io/docs/reference/kubectl/overview/) using ``` brew cask install kubectl ```

## Start docker and minikube
- Start minikue:  ``` minikube start ```
- Use minikube's built-in docker: ``` eval $(minikube docker-env) ```
- Setup a local registry, so Kubernetes can pull the image(s) from there
  ``` docker run -d -p 5000:5000 --restart=always --name registry registry:2 ```

## Build docker image with springboot application
- clone code from this repo, this repository has Dockerfile, deployment and service yaml files ``` clone  https://github.com/vijayvangapandu/springboot-kubernetes-example.git ```
- Build and package the code: ``` mvn clean install ```
- Modify the Dockerfile to change the artifact: ``` ex: ADD target/XXX.war /var/lib/jetty/webapps/ ```



