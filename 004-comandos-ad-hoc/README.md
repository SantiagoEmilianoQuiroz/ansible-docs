# Comandos ad-hoc

## **Que es un inventario?**

Es un fichero que contiene todas las maquinas con las que vamos a trabajar

## Crear un inventarion y probar un comando

Documentación de la prueba de conectividad con el módulo `ping` de Ansible, resolución de error de autenticación SSH y configuración del intérprete de Python.

Para esta prueba se utilizo la maquina virtual debian 13 configurada en el laboratorio de la carpeta 003-nodos-gestionados

El **inventario** se encuentra en el archivo maquinas dentro de la carpeta practica en este repositorio

### 1. ⚠️Error Inicial: `Permission denied (publickey,password)`

Al ejecutar el comando ad-hoc básico sin especificar el usuario remoto:

```
ansible -i maquinas all -m ping
```

Se obtuvo el siguiente error:

```text
[ERROR]: Task failed: Failed to connect to the host via ssh: santi@192.168.1.103: Permission denied (publickey,password).
192.168.1.103 | UNREACHABLE! => {
    "changed": false,
    "msg": "Task failed: Failed to connect to the host via ssh: santi@192.168.1.103: Permission denied (publickey,password).",
    "unreachable": true
}
```

### Causa
Por defecto, Ansible intenta conectarse al nodo gestionado utilizando el mismo nombre de usuario de la sesión local (`santi`). Al no existir dicho usuario o no tener configuradas sus credenciales en el servidor destino (`192.168.1.103`), la conexión SSH fue rechazada.

### ✅Solución
Especificar explícitamente el usuario autorizado en el servidor destino (`ansible`) mediante la bandera `-u`:

```bash
ansible -i maquinas all -u ansible -m ping
```

#### Resultado exitoso (`pong`)
```text
192.168.1.103 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.13"
    },
    "changed": false,
    "ping": "pong"
}
```

### 2. ⚠️Advertencia: `Interpreter Discovery`

Durante la ejecución exitosa, Ansible mostró la siguiente advertencia:

```text
[WARNING]: Host '192.168.1.103' is using the discovered Python interpreter at '/usr/bin/python3.13', 
but future installation of another Python interpreter could cause a different interpreter to be discovered.
```

### Causa
Ansible requiere un intérprete de Python en el host remoto para ejecutar sus módulos. Al no estar definido manualmente, Ansible realizó una búsqueda automática (*Interpreter Discovery*), encontrando `/usr/bin/python3.13`, y advierte que futuras instalaciones de Python podrían alterar esta selección.

### ✅Solución (Buenas Prácticas)
Para evitar escribir `-u ansible` en cada comando y eliminar la advertencia del intérprete, se pueden definir ambas variables directamente en el archivo de inventario (`maquinas`) o en `ansible.cfg`:

**Opción A: En el archivo de inventario (`maquinas`)**
```ini
[servidores]
192.168.1.103 ansible_user=ansible ansible_python_interpreter=/usr/bin/python3.13
```

**Opción B: De forma global en `ansible.cfg`**
```ini
[defaults]
inventory = ./maquinas
remote_user = ansible
interpreter_python = auto_silent
```

## Ejemplo con varias maquinas

Para crear las maquinas virtuales de este ejercicio se utilizara el laboratorio de base que se encuentra en la raiz del proyecto

## Coamandos ad-hoc
## Recuperar configuracion del sustema. Modulo Setup
## Copiando ficheros. Copy
## Paquetes del sistema. Yum y Service
## Practica. Instalar Apache en un debian
## Escalada de privilegios
## Practica. Escalada de privilegios
## Ejemplo password
## Laboratorio