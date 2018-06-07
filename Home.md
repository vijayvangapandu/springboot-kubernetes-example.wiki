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
- Change your working directory to where the Dockerfile is, in this case it is at same place as pom file
- Build docker file locally : ``` docker build . --tag inventory ``` this will build image with name "inventory"
- Publish to local repo: ``` docker tag inventory localhost:5000/inventory:1.0-SNAPSHOT ```
- Make sure images are in repo with ``` docker images ```

## Deploy workloads to kubernetes
- Open inventory-deployment.yaml file and change the image to localhost:5000/inventory:1.0-SNAPSHOT
- Open inventory-service.yaml file and make sure that service name is correct
- Deploy the workload: ``` kubectl create -f inventory-deployment.yaml ```
- Create service: ``` kubectl create -f inventory-service.yaml  ```
- Find the exposed service url by running ``` minikube service inventory --url ``` command

You can also open dashboard with command ``` minikube dashboard ```

## Cleanup
- Delete deployment: ``` kubectl delete -f inventory-deployment.yaml ```
- Delete service:    ``` kubectl delete -f inventory-service.yaml ```
- Stop kubernetes:   ``` minikube stop ```
- Delete minikube:   ``` minikube delete ```
- Delete config  :   ``` rm -rf ~/.minikube .kube; ```
- Uninstall kubectl: ``` brew uninstall kubectl; ```
- Uninstall other resouces: ``` brew cask uninstall docker virtualbox minikube; ```




