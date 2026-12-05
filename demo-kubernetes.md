# Demo de Kubernetes con tres nodos

Guía adaptada de la demo académica de **Javier Garzás Calero**. El guion original utilizaba Play with Kubernetes para la demostración y describía la preparación de las máquinas en VirtualBox. Esta guía reúne el flujo para un laboratorio con máquinas virtuales.

La demo usó Kubernetes **1.32**, fuera de soporte desde el 28 de febrero de 2026. Úsala como referencia histórica en un entorno de laboratorio aislado. [Estado de la versión](https://kubernetes.io/releases/1.32/).

## 1. Preparar las máquinas

| Nodo | Papel | vCPU | RAM | IPv4 de ejemplo |
| --- | --- | ---: | ---: | --- |
| `k8s-control` | Plano de control | 2 | 3 GB | `10.0.2.15` |
| `k8s-worker1` | Worker | 2 | 2 GB | `10.0.2.4` |
| `k8s-worker2` | Worker | 2 | 2 GB | `10.0.2.5` |

Conecta las tres máquinas Ubuntu a una misma **Red NAT** de VirtualBox para que puedan comunicarse y descargar paquetes. El modo **NAT** por máquina crea redes separadas de forma predeterminada. Comprueba las IPv4 con `ip -br -4 addr` y reserva direcciones en la red del laboratorio o configúralas para que no cambien entre reinicios. [Modos de red de VirtualBox](https://www.virtualbox.org/manual/ch06.html#networkingmodes).

Ejecuta solo el comando que corresponde a cada máquina.

```bash
sudo hostnamectl set-hostname k8s-control
sudo hostnamectl set-hostname k8s-worker1
sudo hostnamectl set-hostname k8s-worker2
```

Añade las tres entradas en `/etc/hosts` de cada nodo. Sustituye las IP de ejemplo por las de tu red si son distintas. Comprueba con `getent ahostsv4 k8s-control` que se resuelve la IP esperada y con `ping -c 3 k8s-control` que los workers alcanzan el nodo de control.

```text
10.0.2.15 k8s-control
10.0.2.4  k8s-worker1
10.0.2.5  k8s-worker2
```

## 2. Preparar Ubuntu en los tres nodos

Carga `overlay` para el almacenamiento de los contenedores y `br_netfilter` para el procesamiento del tráfico del bridge. Activa el reenvío IP y deshabilita swap para esta configuración de kubelet. Si necesitas que el cambio de swap persista tras reiniciar, revisa y comenta las entradas de tipo `swap` en `/etc/fstab` de estas máquinas de laboratorio.

```bash
sudo tee /etc/modules-load.d/containerd.conf >/dev/null <<'EOF'
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

sudo tee /etc/sysctl.d/99-kubernetes-cri.conf >/dev/null <<'EOF'
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF
sudo sysctl --system
sudo swapoff -a
```

Instala containerd. En máquinas nuevas, puedes partir de su configuración predeterminada.

```bash
sudo apt-get update
sudo apt-get install -y containerd ca-certificates curl gpg
sudo install -d /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
```

En `/etc/containerd/config.toml`, comprueba que `cri` está habilitado y configura `SystemdCgroup = true` en las opciones de **runc**. La sección TOML depende de la versión de containerd. Así, containerd y kubelet usan el mismo controlador de cgroups. [Guía de runtimes de Kubernetes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/#containerd).

```bash
sudo systemctl enable containerd
sudo systemctl restart containerd
systemctl is-active containerd
```

## 3. Instalar las herramientas de Kubernetes en los tres nodos

Usa el mismo repositorio de paquetes en las tres máquinas. `kubeadm` inicializa el clúster, `kubelet` ejecuta y supervisa los pods del nodo y `kubectl` se comunica con la API. [Instalación oficial de kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/).

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.32/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.32/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable --now kubelet
```

## 4. Inicializar el control y añadir los workers

En **`k8s-control`**, usa su IPv4 real en `--apiserver-advertise-address`. Comprueba que `192.168.0.0/16`, la red de pods de este ejemplo, no se solapa con la red de las máquinas ni con la red de servicios de Kubernetes. [Creación de un clúster con kubeadm 1.32](https://v1-32.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/).

```bash
sudo kubeadm init \
  --kubernetes-version "$(kubeadm version -o short)" \
  --apiserver-advertise-address=10.0.2.15 \
  --pod-network-cidr=192.168.0.0/16

mkdir -p "$HOME/.kube"
sudo cp -i /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"
chmod 600 "$HOME/.kube/config"

kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.30.3/manifests/calico.yaml
```

Usa en cada worker el comando de incorporación que generó `kubeadm init`, con privilegios de administrador. Si caducó, genera uno nuevo desde el nodo de control con `sudo kubeadm token create --print-join-command`. Guarda el comando generado y el archivo de configuración de administrador dentro de tu entorno de laboratorio.

Tras incorporar el primer worker, consulta los dos nodos con `kubectl get nodes -o wide`. Incorpora el segundo worker y repite la consulta. El resultado esperado son los tres nodos con estado `Ready`. Si alguno queda en `NotReady`, revisa también `kubectl -n kube-system get pods -o wide` desde el nodo de control.

## 5. Probar un pod NGINX

Desde **`k8s-control`**:

```bash
kubectl run nginx --image=nginx
kubectl wait --for=condition=Ready pod/nginx --timeout=120s
kubectl get pod nginx -o wide
kubectl describe pod nginx
kubectl explain pod.spec.containers
```

La demo termina mostrando en qué worker se ejecuta el pod y cómo consultar su estado y los eventos. Para probar además la respuesta HTTP, ejecuta `kubectl port-forward pod/nginx 8080:80` en un terminal del nodo de control y `curl -I http://127.0.0.1:8080` en otro. Después de cerrar el reenvío, elimina el pod de muestra con `kubectl delete pod nginx`.
