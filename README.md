# Laboratorio de administración Linux y Kubernetes

Proyecto académico de **Javier Garzás Calero**. La demo principal monta un clúster **Kubernetes de tres nodos Ubuntu en VirtualBox**. Parte de un nodo de control, incorpora dos workers y comprueba el clúster ejecutando un pod NGINX.

```mermaid
flowchart LR
    subgraph NET["Red compartida de VirtualBox"]
        CP["k8s-control · API de Kubernetes"]
        W1["k8s-worker1 · containerd"]
        W2["k8s-worker2 · containerd"]
        CP --- W1
        CP --- W2
    end
    CNI["Calico · red de pods"] --- NET
    APP["Pod NGINX · demo"] -. "Se programa en un worker" .-> NET
```

| Tecnología | Papel en la demo |
| --- | --- |
| Ubuntu y VirtualBox | Tres máquinas virtuales con conectividad entre nodos |
| Linux y systemd | Módulos del kernel, reenvío IP y gestión de servicios |
| containerd | Runtime de los contenedores |
| kubeadm, kubelet y kubectl | Inicialización, incorporación de workers y operación del clúster |
| Calico y NGINX | Red de pods y carga de trabajo para comprobar el despliegue |

## Guías

- [Demo de Kubernetes con kubeadm](demo-kubernetes.md). Preparación de las máquinas, instalación, incorporación de workers y verificación con NGINX.
- [Laboratorio de red interna y SSH](laboratorio.md). Práctica complementaria de conectividad, OpenSSH y systemd en dos máquinas virtuales.

La demo original usó Kubernetes 1.32. La guía conserva esa versión como referencia académica y registra las condiciones de reproducción. [Estado oficial de Kubernetes 1.32](https://kubernetes.io/releases/1.32/).

Referencia complementaria de la asignatura. [Módulo Kubernetes de Puppet Labs](https://github.com/puppetlabs/puppetlabs-kubernetes).
