# Laboratorio de administración Linux

Laboratorio académico de **Javier Garzás Calero** sobre redes virtuales, acceso remoto y gestión de servicios en Linux. A partir de dos máquinas en **VirtualBox**, comprueba cómo un cliente llega a un servidor por una red interna y cómo se configura y verifica el servicio **OpenSSH** con **systemd**.

```mermaid
flowchart LR
    A["VM cliente · 192.168.56.11"] <-->|"Red interna · lab-gar"| B["VM servidor · 192.168.56.10"]
    B --> C["Adaptador NAT · instalación de paquetes"]
```

| Componente | Uso en el laboratorio |
| --- | --- |
| VirtualBox | Red interna entre las máquinas y NAT para descargar paquetes |
| Linux e iproute2 | Direccionamiento y comprobación de interfaces |
| OpenSSH | Conexión remota con una cuenta del laboratorio |
| systemd | Activación, estado y registros del servicio SSH |

## Reproduce el laboratorio

Sigue la [guía de configuración y verificación](laboratorio.md). La guía incluye el direccionamiento de ejemplo, la instalación del servicio y una prueba de conexión desde el cliente.

Como referencia complementaria de la asignatura se exploró el módulo [puppetlabs-kubernetes](https://github.com/puppetlabs/puppetlabs-kubernetes), desarrollado por Puppet Labs.
