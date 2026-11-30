# Instalacion de Ansible

## Requisitos

### Control Nodes :

- Servidor Linux
- Tener instalado WSL (Windows Subsystem for Linux) si quiero usar un Windows Server
- Python 3.8 o superior
- Tener instalado PIP
- Módulo SSH instalado
- Existen paquetes preparados para distintos Linux

### Manages Nodes:

- Tener instalado SSH en servidores Linux
- Se usa WinRM para servidores Windows
- Python

### Ansible-core.

- Distribución mínima

### Ansible

- Distribución normal, con un conjunto de módulos, plugins, playbooks, etc.

## Instalar Ansible en Debian

1. **Actualizar repositorios**

```
sudo apt update && sudo apt upgrade -y

```

2. **Instalar Ansible desde el repositorio oficial**

```
sudo apt install ansible -y

# Solo para el nuecleo minimo
sudo apt install ansible-core -y

```

3. **Verificar la instalacion**

```
ansible --version

```

