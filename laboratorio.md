# Red interna y acceso SSH

## Preparar las máquinas

Usa dos invitados Linux con una cuenta propia y acceso a `sudo`. Los comandos de paquetes y el nombre del servicio corresponden a Debian o Ubuntu con systemd. En VirtualBox, asigna a cada invitado un adaptador en modo **Red interna** llamado `lab-gar`. Añade un adaptador **NAT** a las máquinas que necesiten acceder a los repositorios de paquetes.

Dentro de cada invitado, identifica con `ip -br link` la interfaz del adaptador de red interna. El ejemplo usa `enp0s8`. En el servidor:

```bash
sudo ip link set enp0s8 up
sudo ip addr add 192.168.56.10/24 dev enp0s8
```

En el cliente:

```bash
sudo ip link set enp0s8 up
sudo ip addr add 192.168.56.11/24 dev enp0s8
ping -c 3 192.168.56.10
```

Las direcciones agregadas con `ip addr add` son temporales. Antes de probar SSH, comprueba con `ip -br addr` que cada invitado tiene su dirección en la interfaz interna.

## Activar y comprobar SSH

En el servidor:

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable --now ssh
systemctl is-active ssh
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

En el cliente, reemplaza `usuario` por la cuenta existente en el servidor. Compara la huella del servidor cuando el cliente la pida por primera vez.

```bash
ssh usuario@192.168.56.10
hostname
exit
```

El criterio de éxito es que el cliente alcance la IP interna, el servicio responda `active` y `hostname` muestre el nombre del servidor dentro de la sesión remota. Para consultar el registro, ejecuta en el servidor `sudo journalctl -u ssh -n 25 --no-pager`.
