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

Para crear las maquinas virtuales de este ejercicio se utilizara el laboratorio de base que se encuentra en el siguiente link `https://github.com/SantiagoEmilianoQuiroz/base-lab-ansible`

```
# Para llamar a todas las maquinas
ansible all -m ping

# Para llamar a una maquina en especial
ansible -i ubuntu -m ping

```

## Coamandos ad-hoc

Son comandos que ejecutan de manera rapida una instruccion hacia las maquinas remotas, el problema de estos comandos es que no son reutilizables. Son utiles para pruebas rapidas


### `command`

El módulo command (o ansible.builtin.command) en Ansible ejecuta comandos directamente en los servidores destino sin pasar por un shell (sh/bash). Es el módulo por defecto cuando ejecutas comandos ad-hoc sin indicar -m.

**Características clave:**

-  **Más seguro y predecible**: al no invocar un shell, no interpreta variables de entorno del shell ni caracteres especiales de expansión, reduciendo riesgos de inyección.

- **Sin tuberías ni redirecciones**: no admite |, >, <, && ni ;. Si necesitas eso, usa ansible.builtin.shell.

-  **No es idempotente por sí solo**: Ansible asume que hubo un cambio (changed) salvo que uses opciones como creates o removes para condicionar su ejecución.

```
ansible ubuntu -m command -a "ls -l /"

```

### `shell`

El módulo shell (o ansible.builtin.shell) ejecuta comandos a través de un intérprete de comandos (shell) en el nodo remoto, por defecto /bin/sh. Se usa cuando necesitas funcionalidades propias de la terminal que el módulo command no soporta.

**Diferencias principales frente a `command`**

- Soporta operadores de shell: Puedes encadenar comandos y manipular salidas usando tuberías (|), redirecciones (>, >>, <), operadores lógicos (&&, ||) y punto y coma (;).

- Interpreta variables de entorno: Expande variables del sistema remoto como $HOME, $PATH o comodines como *.

- Mayor riesgo de seguridad: Al pasar por un shell, es vulnerable a inyección de comandos si incluyes variables externas sin filtrar (se recomienda usar el filtro | quote de Jinja2).

- Intérprete personalizable: Puedes cambiar el shell por defecto (por ejemplo, a /bin/bash) usando el parámetro executable.

```
ansible ubuntu-01 -m shell -a "ls -l / | grep p"

```


## Recuperar configuracion del sustema. Modulo Setup

El módulo setup (o ansible.builtin.setup) recopila información detallada del sistema remoto (llamada facts o hechos) en formato JSON para que puedas usarla como variables en tus tareas. Es el módulo que Ansible ejecuta automáticamente al iniciar cualquier playbook cuando gather_facts: true está activo.

**Características clave**

- **Inventario de hardware y software**. Extrae datos como el sistema operativo, versión del kernel, direcciones IP, memoria RAM, procesadores, discos y variables de entorno.

- **Modo de solo lectura**. No realiza cambios en el servidor destino y siempre devuelve el estado SUCCESS o ok.

- **Filtrado y rendimiento**. Permite limitar qué datos recolectar mediante los parámetros filter y gather_subset para acelerar la ejecución en infraestructuras grandes.

- **Soporte para hechos locales**. Lee archivos .fact personalizados (en formato JSON, INI o ejecutables) ubicados en /etc/ansible/facts.d en el nodo remoto.

```
ansible ubuntu-01 -m setup

```

## Copiando ficheros. Copy

El módulo copy (o ansible.builtin.copy) transfiere archivos o directorios desde el nodo de control (tu máquina) hacia los servidores remotos. También permite escribir texto directamente en un archivo destino y gestionar sus permisos en una sola tarea.


**Características clave**

- **Totalmente idempotente**. Verifica la suma de comprobación (checksum) del archivo destino. Solo realiza la transferencia si el contenido cambió o si el archivo no existe.

- **Gestión de permisos y propietarios**. Permite definir owner, group y mode (por ejemplo, '0644') al momento de copiar.

- **Respaldos y validación**. Con backup: true guarda una copia con marca de tiempo antes de sobrescribir. Con validate ejecuta un comando de prueba (como visudo -cf %s) antes de aplicar el archivo final.

- **Copia interna en el remoto**. Si usas remote_src: true, busca el archivo de origen dentro del propio servidor destino en lugar del nodo de control.

```
ansible debian -m copy -a "src=prueba.txt dest=/tmp/prueba.txt"

```


**Desglose pieza por pieza**

- **ansible**: Es el binario principal para ejecutar tareas puntuales (ad-hoc) directamente desde la terminal sin necesidad de escribir un archivo playbook en YAML.

- **debian**: Es el patrón de objetivos (target). Le indica a Ansible que ejecute la acción únicamente sobre los hosts o el grupo llamado debian definidos en tu archivo de inventario.

- **-m copy**: Especifica el módulo que se va a utilizar. En este caso llama al módulo copy (forma corta de ansible.builtin.copy) encargado de transferir archivos.

- **-a "..."**: Pasa los argumentos que necesita el módulo copy para funcionar.

- **src=prueba.txt**: Define el origen (source). Busca el archivo prueba.txt dentro de tu directorio de trabajo actual en el nodo de control (la máquina desde donde lanzas el comando).

- dest=/tmp/prueba.txt: Define el destino (destination). Indica la ruta exacta y el nombre con el que se guardará el archivo dentro de cada servidor remoto.

## Paquetes del sistema. Yum y Service
## Practica. Instalar Apache en un debian
## Escalada de privilegios
## Practica. Escalada de privilegios
## Ejemplo password
## Laboratorio