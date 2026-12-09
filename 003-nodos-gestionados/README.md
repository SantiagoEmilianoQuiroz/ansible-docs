# Nodos gestionados

## Introduccion a los nodos gestionados

### **Que es un nodo gestionado?**

Un **nodo gestionado (Managed Node)** en Ansible es cualquier dispositivo o servidor que Ansible administra de forma remota. Puede ser un servidor Linux, una máquina virtual, un servidor cloud o incluso un dispositivo de red.

En estos nodos normalmente **no necesitas instalar Ansible**. Ansible se ejecuta desde otra máquina y se conecta a ellos, generalmente mediante SSH, para ejecutar tareas.

![alt text](image.png)

![alt text](image-1.png)

## Requisitos para usar Ansible

### **Requisitos básicos**


1. **Sistema operativo compatible**

Linux, Unix u otros sistemas compatibles con el método de conexión que utilices.

2. **Acceso SSH**

Debe permitir que Ansible se conecte remotamente, normalmente mediante SSH.

3. **Python instalado**

Normalmente se necesita Python para ejecutar los módulos de Ansible.

4. **Usuario de acceso**

Una cuenta que Ansible pueda utilizar para iniciar sesión.

5. **Conectividad de red**

El nodo de control debe poder alcanzar el nodo gestionado, normalmente por el puerto TCP 22.

# Laboratorio

## Configuracion de SSH, creacion de usuario y acceso sin password

### 1. **Creacion del servidor**

### 2. **Configuracion IP del servidor y conexion SSH****

### 3. **Configuracion SSH sin contraseñas**