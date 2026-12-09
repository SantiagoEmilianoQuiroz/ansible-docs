# **Laboratorio:**  Configuracion de SSH, creacion de usuario y acceso sin password

- **Creacion del servidor**

- **Configuracion IP del servidor y conexion SSH****

- **Configuracion SSH sin contraseñas**

### 1. **Creacion del servidor**

La coneccion sera desde mi maquina host (Debian 13) a un servidor en Virtual Box

**🟢Paso 1:** Descargar la imagen ISO de Debian 13

https://www.debian.org/

**🟢Paso 2:** Crear la maquina virtual en Virtual Box y asignar los siguientes recursos

![alt text](image-1.png)

UserName:
- ansible

Nombre servidor:
- debian-ansible-node01

Contraseña:
- password

![alt text](image-2.png)

En el disco virtual, seleccionar:
- VDI.
- Dynamically allocated (reservado dinámicamente).
- 20 GB.
No ocupará los 20 GB inmediatamente, sino que irá creciendo conforme se utilice.

**🟢Paso 3:** Configurar la red en Virtual Box

`VM → Settings → Network.`

**Adaptador 1 — NAT**

**🟢Paso 4:** Instañar debian server

### **⚠️WARNING**

Al querer iniciar la instalacion se bloquea la accion y aparece el siguiente error

![alt text](image-3.png)

### **¿Por qué ocurre este problema?**

- **Conflicto con KVM en Linux:** El mensaje indica que la extensión KVM (el hipervisor nativo del kernel de Linux) está activa. En versiones recientes del kernel de Linux (como 6.12 o posteriores), KVM suele cargar automáticamente los módulos de virtualización al arrancar el equipo, bloqueando a VirtualBox.

- **Uso exclusivo del hardware:** Los procesadores AMD solo permiten que un hipervisor controle las funciones de aceleración por hardware (AMD-V) a la vez.

### **SOLUCION**

Ejecutar el siguiente comando para liberar en AMD-V en el sistema anfitrion:

```
sudo modprobe -r kvm_amd kvm
```

### 2. **Configuracion IP del servidor y conexion SSH**

**🟢Paso 1:**Ejecutar el siguiente comando para ver la ip del servidor:

```
sudo modprobe -r kvm_amd kvm
```
Salida elemplo 

```
enp0s8 UP 192.168.56.101/24
```

**🟢Paso 2:**Verificar la conectividad del servidor. Desde la maquina host hacemos un ping al servidor

```
ping -c 4 192.168.56.101

```

Si funciona recibimos la siguiente respuesta (ejemplo)

```
64 bytes from 192.168.56.101: icmp_seq=1 ttl=64 time=0.5 ms
64 bytes from 192.168.56.101: icmp_seq=2 ttl=64 time=0.4 ms
```

**🟢Paso 3:**Conectamos por ssh. Podemos verigicar si ssh esta instalado y activado de la siguinte manera

```

which sshd

o

dpkg -l | grep openssh-server 

# Para verihficar que ssh este activo

systemctl status sshd
```


En caso de que no este instalado ejecutar el siguiente comando:

```
sudo apt install openssh-server -y

```

Verificar que el servicio esté activo:

```
sudo systemctl status s
sh

```

En caso que no lo este se activa con el siguinte comando:

```
sudo systemctl enable ssh

```

**🟢Paso 4:**Conectarse por ssh desde la maquina host:

```
ssh ansible@192.168.56.101

```

**Conexion SSH exitosa**

![alt text](image-4.png)

### 3. **Configuracion SSH sin contraseñas**

**🟢Paso 1:**Generar una clave SSH en el pc Host

Primero podemos comprobar si ya hay una clave ssh:

```
ls -la ~/.ssh

```

Si ya tienes una clave **id_ed25519** y **id_ed25519.pub**, puedes reutilizarla. Si no, genera una nueva:

```
ssh-keygen -t ed25519 -C "ansible-lab"

```

Cuando te pregunte dónde guardarla, presiona Enter para utilizar la ruta por defecto:

```
/home/santi/.ssh/id_ed25519

```

**🟢Paso 1:**Copiar tu clave pública al servidor

Ejecutar desde la maquina HOST:

```
ssh-copy-id -i ~/.ssh/id_ed25519.pub ansible-user@192.168.56.101

```

Te pedirá la contraseña del usuario ansible-user que creaste anteriormente.

## ✅Objetivo cumplido

![alt text](image-5.png)