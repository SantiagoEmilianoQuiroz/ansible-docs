# Introduccion a ansible

## Que es Ansible?

Ansible es un producto de tipo Open Source que **permite gestionar la configuración , la implementación , el aprovisionamiento y la automatización de nuestra infraestructura**.

- Tiene gran fiabilidad, consistencia y escalabilidad
- Es una herramienta muy fácil de configurar y utilizar
- No necesita agentes como otros productos, sino que trabaja básicamente a través de SSH 
- Es fácil de utilizar ya que usa características de Infrastructure As Code (IaC)
- Esta técnica que permite crear ficheros de configuración, para gestionar y provisionar nuestra infraestructura sin necesidad de realizar procesos manuales
- En el caso de ansible se utilizan unos componentes denominados PlayBooks desde los que se implementa todo el trabajo 

### Algunas de las características que tiene son las siguientes:**

- Preparación: nos permite instalar y configurar la infraestructura de TI. Entre ellas tenemos la preparación de servidores, redes, usuarios, servicios ,etc.
- Gestión de la configuración : nos permite configurar de manera rápida y sencilla nuestro entorno. Nos permite mantener los sistemas en un estado “deseado” y correcto.
- Despliegue de aplicaciones se pueden desplegar e instalar aplicaciones a múltiples sistemas y de forma coordinada
- Orquestación: nos permite organizar todos nuestros componentes para que se relacionen de manera correcta.
- Seguridad: nos permite establecer políticas de seguridad para los distintos equipos y entornos con los que trabajemos 

## Competidores

### Red Hat Ansible Automation Platform
- En realidad se trata de una versión Enterprise de ansible.
- Red hat adquirió la compañía ansible en el año 2015 y la incorporó a su portfolio
- Utiliza como base la versión Open Source de ansible para ofrecer un producto con más opciones y características orientado a clientes finales

### Terraform
- Es un producto de tipo Open Source e Infrastructure as Code, Que está muy orientado al cloud. utiliza el lenguaje HCL de HashiCorp

### Chef
- Es una herramienta basada en Ruby y que está basada en agentes. Usa un mecanismo llamado “recetas” (recipes) 

### Puppet
- También es un producto Open Source y basado en agentes. también utiliza Ruby y gestiona la configuración a través de ficheros manifest.

### Salt:
- es un entorno Open Source promovido por Vmware. está basado en Python y YAML