[![Setup Kubernetes](https://github.com/ajaychinthapalli/setup-kubernetes/actions/workflows/start-kubernetes.yaml/badge.svg?branch=main)](https://github.com/ajaychinthapalli/setup-kubernetes/actions/workflows/start-kubernetes.yaml)[![Kubernetes Configuration Options](https://github.com/ajaychinthapalli/setup-kubernetes/actions/workflows/config-options.yaml/badge.svg)](https://github.com/ajaychinthapalli/setup-kubernetes/actions/workflows/config-options.yaml)
[![Kubernetes Build & Deploy](https://github.com/ajaychinthapalli/setup-kubernetes/actions/workflows/build-deploy.yaml/badge.svg)](https://github.com/ajaychinthapalli/setup-kubernetes/actions/workflows/build-deploy.yaml)
# About My Mac (macOS 15.7.4 Sequoia)
```text
Chip                 :	Apple M3
Architecture         :	arm64
macOS                :	15.7.4
```

# Requirements
Minikube needs hardware virtualization.

**Apple Silicon (M1/M2/M3/…)** – there is no `VMX` flag (that's Intel-only), so the old check returns nothing. Check Hypervisor.framework support instead:
```text
bash-5.3$ uname -m
arm64
bash-5.3$ sysctl -n machdep.cpu.brand_string
Apple M3
bash-5.3$ sysctl kern.hv_support
kern.hv_support: 1
```
`kern.hv_support: 1` means you're good!

**Intel Macs** – check for VT-x:
```text
sysctl -a | grep machdep.cpu.features | grep VMX
```
If there's output, you're good.

# Prerequisites
- kubectl
- docker (Docker Desktop)
- minikube
- virtualbox (optional – minikube's VirtualBox driver doesn't support Apple Silicon; the **docker** driver is used below)
```text
brew update
brew install kubectl
brew install --cask docker-desktop virtualbox
brew install minikube
```
> Note: after upgrading Docker Desktop via Homebrew, open `Docker.app` once so it can reinstall its privileged helpers.

# Verification
```text
bash-5.3$ docker --version
Docker version 29.1.3, build f52814d454
bash-5.3$ docker-compose --version
Docker Compose version v5.7.1
bash-5.3$ minikube version
minikube version: v1.39.0
commit: 7a9f6a841470a207de8cf4bafcccee0969d8ba10
bash-5.3$ kubectl version --client
Client Version: v1.37.3
Kustomize Version: v5.8.1
```

# Start
Make sure Docker Desktop is running, then:
```text
minikube start
```
Expected output:
```text
bash-5.3$ minikube start
😄  minikube v1.39.0 on Darwin 15.7.4 (arm64)
✨  Automatically selected the docker driver. Other choices: virtualbox, ssh
📌  Using Docker Desktop driver with root privileges
👍  Starting "minikube" primary control-plane node in "minikube" cluster
🚜  Pulling base image v0.0.51 ...
💾  Downloading Kubernetes v1.37.0 preload ...
    > gcr.io/k8s-minikube/kicbase:  470.53 MiB / 470.53 MiB  100.00% 28.10 MiB
    > preloaded-images-k8s-v18-v1...:  311.77 MiB / 311.77 MiB  100.00% 14.80 M
🔥  Creating docker container (CPUs=2, Memory=4000MB) ...
📦  Preparing Kubernetes v1.37.0 on containerd 2.3.4 ...
🔗  Configuring CNI (Container Networking Interface) ...
🔎  Verifying Kubernetes components...
    ▪ Using image gcr.io/k8s-minikube/storage-provisioner:v5
🌟  Enabled addons: storage-provisioner, default-storageclass
🏄  Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
```
Great! You now have a running Kubernetes cluster locally. With the docker driver, minikube runs the Kubernetes node as a container inside Docker Desktop.

> Need more resources? `minikube delete && minikube start --cpus=4 --memory=8g`

# Check k8s
```text
bash-5.3$ kubectl get nodes
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   29s   v1.37.0
```

# (Optional) Use minikube's built-in container runtime
```text
eval $(minikube docker-env)
```
> ⚠️ Recent minikube versions default to the **containerd** runtime, where `docker-env` is experimental:
> ```text
> ❗  Using the docker-env command with the containerd runtime is a highly experimental feature, please provide feedback or contribute to make it better
> ```
> `docker ps` works, but `docker run` and `docker build` fail with `Error response from daemon: 404 page not found`. **Don't** add this to `.bash_profile` / `.zshrc`.
> If you want the classic workflow, start minikube with `minikube start --container-runtime=docker`.

Revert back to the host (Docker Desktop) daemon with:
```text
eval $(minikube docker-env -u)
```
While pointed at minikube, `docker ps` shows the cluster's containers:
```text
bash-5.3$ docker ps
CONTAINER ID   IMAGE                                             COMMAND                  CREATED              STATUS    PORTS     NAMES
c1f15d2749ab   registry.k8s.io/coredns/coredns:v1.14.6           "/coredns -conf /etc…"   About a minute ago   Up                  k8s://kube-system/coredns-559f6c778d-djp4d/coredns
a97119750b49   registry.k8s.io/pause:3.10.2                      "/pause"                 About a minute ago   Up                  k8s://kube-system/coredns-559f6c778d-djp4d
721ea45368bc   gcr.io/k8s-minikube/storage-provisioner:v5        "/storage-provisioner"   About a minute ago   Up                  k8s://kube-system/storage-provisioner/storage-provisioner
7fad620b3455   registry.k8s.io/pause:3.10.2                      "/pause"                 About a minute ago   Up                  k8s://kube-system/storage-provisioner
5098cef15828   kindest/kindnetd:v20260820-69b56db7               "/bin/kindnetd"          About a minute ago   Up                  k8s://kube-system/kindnet-vlxxn/kindnet-cni
4e149260c75c   registry.k8s.io/kube-proxy:v1.37.0                "/usr/local/bin/kube…"   About a minute ago   Up                  k8s://kube-system/kube-proxy-fltkh/kube-proxy
fe65bf32c250   registry.k8s.io/pause:3.10.2                      "/pause"                 About a minute ago   Up                  k8s://kube-system/kube-proxy-fltkh
ddb8efb3d79b   registry.k8s.io/pause:3.10.2                      "/pause"                 About a minute ago   Up                  k8s://kube-system/kindnet-vlxxn
60ce3b83142f   registry.k8s.io/etcd:3.7.0-0                      "etcd --advertise-cl…"   About a minute ago   Up                  k8s://kube-system/etcd-minikube/etcd
4fdf7c68f8ab   registry.k8s.io/kube-apiserver:v1.37.0            "kube-apiserver --ad…"   About a minute ago   Up                  k8s://kube-system/kube-apiserver-minikube/kube-apiserver
7d578e9b3574   registry.k8s.io/kube-scheduler:v1.37.0            "kube-scheduler --au…"   About a minute ago   Up                  k8s://kube-system/kube-scheduler-minikube/kube-scheduler
0f0bc0bc51af   registry.k8s.io/kube-controller-manager:v1.37.0   "kube-controller-man…"   About a minute ago   Up                  k8s://kube-system/kube-controller-manager-minikube/kube-controller-manager
677e2531c7b1   registry.k8s.io/pause:3.10.2                      "/pause"                 About a minute ago   Up                  k8s://kube-system/kube-controller-manager-minikube
c18457f6279d   registry.k8s.io/pause:3.10.2                      "/pause"                 About a minute ago   Up                  k8s://kube-system/kube-scheduler-minikube
b20d026e9dc1   registry.k8s.io/pause:3.10.2                      "/pause"                 About a minute ago   Up                  k8s://kube-system/kube-apiserver-minikube
f0ef452f870b   registry.k8s.io/pause:3.10.2                      "/pause"                 About a minute ago   Up                  k8s://kube-system/etcd-minikube
```

# Build, deploy and run an image on your local k8s setup
The simplest path is to build with Docker Desktop and **load** the image straight into minikube – no registry needed.

## Build
- Point Docker back at Docker Desktop and use its builder:
```text
eval $(minikube docker-env -u)
docker buildx use desktop-linux
```
- Build the Dockerfile (`FROM httpd:2.4-alpine` + `COPY ./index.html /usr/local/apache2/htdocs/`):
```text
bash-5.3$ docker build . --tag my-app
[+] Building 2.8s (8/8) FINISHED                                         docker:desktop-linux
 => [internal] load build definition from Dockerfile                                    0.0s
 => [internal] load metadata for docker.io/library/httpd:2.4-alpine                     1.0s
 => [internal] load .dockerignore                                                       0.0s
 => [internal] load build context                                                       0.0s
 => [1/2] FROM docker.io/library/httpd:2.4-alpine@sha256:32bd0639bcc4917ef1fd9363...    1.2s
 => [2/2] COPY ./index.html /usr/local/apache2/htdocs/                                  0.2s
 => exporting to image                                                                  0.4s
 => => naming to docker.io/library/my-app:latest                                        0.0s
 => => unpacking to docker.io/library/my-app:latest                                     0.4s
```
- Tag it with a version:
```text
docker tag my-app localhost:5000/my-app:0.1.0
```
- `docker images` should now include:
```text
bash-5.3$ docker images
IMAGE                          ID             DISK USAGE   CONTENT SIZE
localhost:5000/my-app:0.1.0    c7037275f3c1        106MB         21.2MB
my-app:latest                  c7037275f3c1        106MB         21.2MB
```
- Load the image into the minikube cluster:
```text
bash-5.3$ minikube image load localhost:5000/my-app:0.1.0
bash-5.3$ minikube image ls | grep my-app
localhost:5000/my-app:0.1.0
```
> Use a versioned tag (not `:latest`) so the default `imagePullPolicy` is `IfNotPresent` and Kubernetes uses the loaded image instead of trying to pull it.

## Deploy & Run
- Create the Kubernetes objects (`my-app.yml` uses `image: localhost:5000/my-app:0.1.0`):
```text
bash-5.3$ kubectl create -f my-app.yml
deployment.apps/my-app created
service/my-app created
```
- You should now see your pod and your service:
```text
bash-5.3$ kubectl get all
NAME                          READY   STATUS    RESTARTS   AGE
pod/my-app-86db9dbc6c-tdvhl   1/1     Running   0          11s

NAME                 TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
service/kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP        12m
service/my-app       NodePort    10.102.226.78   <none>        80:31411/TCP   3m41s

NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/my-app   1/1     1            1           3m41s

NAME                                DESIRED   CURRENT   READY   AGE
replicaset.apps/my-app-86db9dbc6c   1         1         1       11s
```

### Troubleshooting: `ImagePullBackOff`
If the image wasn't loaded first, the pod gets stuck:
```text
pod/my-app-688c5bfccb-scj22   0/1     ImagePullBackOff   0          20s
```
```text
bash-5.3$ kubectl describe pod my-app-688c5bfccb-scj22 | sed -n '/Events/,$p'
  Warning  Failed     89s (x4 over 2m49s)   kubelet            spec.containers{my-app}: Failed to pull image "localhost:5000/my-app:0.1.0": ... dial tcp [::1]:5000: connect: connection refused
```
Inside the cluster, `localhost` is the minikube node, not your Mac. Fix it by loading the image and restarting:
```text
minikube image load localhost:5000/my-app:0.1.0
kubectl rollout restart deployment my-app
```

### Updating the app
Bump the tag on every build (reloading the same tag won't update running pods):
```text
docker build -t localhost:5000/my-app:0.1.1 .
minikube image load localhost:5000/my-app:0.1.1
kubectl set image deployment/my-app my-app=localhost:5000/my-app:0.1.1
```

## Access the app
```text
bash-5.3$ minikube service my-app --url
http://127.0.0.1:49975
❗  Because you are using a Docker driver on darwin, the terminal needs to be open to run it.
```
Open the URL (the port will differ) and you should see "Hello World!". Keep that terminal open – **don't** press Ctrl-Z (it suspends the tunnel); use a new terminal, or run it in the background with `minikube service my-app --url &`.
![hello-world.png](images%2Fhello-world.png)

## (Optional) Local registry
If you'd rather push to a registry, run it on Docker Desktop (not while `docker-env` is active):
```text
docker run -d -p 5000:5000 --restart=always --name registry registry:2
docker push localhost:5000/my-app:0.1.0
```
> - On macOS, **AirPlay Receiver** listens on port 5000. Disable it (System Settings → General → AirDrop & Handoff) or use `-p 5001:5000`.
> - For minikube to pull from it, start the cluster with `--insecure-registry="host.minikube.internal:5000"` and reference images as `host.minikube.internal:5000/my-app:0.1.0`.

# Kubernetes GUI
```text
bash-5.3$ minikube dashboard
🔌  Enabling dashboard ...
    ▪ Using image docker.io/kubernetesui/dashboard:v2.7.0
    ▪ Using image docker.io/kubernetesui/metrics-scraper:v1.0.8
💡  Some dashboard features require the metrics-server addon. To enable all features please run:

	minikube addons enable metrics-server

🤔  Verifying dashboard health ...
🚀  Launching proxy ...
🤔  Verifying proxy health ...
🎉  Opening http://127.0.0.1:49991/api/v1/namespaces/kubernetes-dashboard/services/http:kubernetes-dashboard:/proxy/ in your default browser...
```

# Delete deployment of my-app
```text
bash-5.3$ kubectl delete deploy my-app
deployment.apps "my-app" deleted from default namespace
bash-5.3$ kubectl delete service my-app
service "my-app" deleted from default namespace
```
You're now good to go and deploy other images!

# Reset
```text
bash-5.3$ minikube stop
✋  Stopping node "minikube"  ...
🛑  Powering off "minikube" via SSH ...
🛑  1 node stopped.
bash-5.3$ minikube delete
🔥  Deleting "minikube" in docker ...
🔥  Deleting container "minikube" ...
🔥  Removing /Users/ajay/.minikube/machines/minikube ...
💀  Removed all traces of the "minikube" cluster.
bash-5.3$ rm -rf ~/.minikube ~/.kube
```
> `rm -rf ~/.kube` also removes kubeconfigs for any other clusters (e.g. EKS) – skip it if you use those.

# Version
Last tested on 2026 November 28th (**macOS 15.7.4, Apple M3**)

Previously tested on 2022 December 12th (macOS High Sierra 10.13.6, Intel Core i5)
