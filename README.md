# Ansible Taller 2 — Roles y Templates

> **Proyecto:** Ansible Roles + Jinja2 Templates
> **Entorno:** AWS Free Tier | Region: us-east-1 (N. Virginia)
> **Stack:** VPC · EC2 · Ansible · Apache httpd · Jinja2 · Roles

---

## ¿Qué construí?

Un sistema de gestión de configuración con Ansible usando roles y templates Jinja2: un rol webserver que instala Apache y despliega HTML/CSS con variables dinámicas, y un rol update_css que actualiza los estilos bajo demanda mediante una variable externa.

---

## Arquitectura

    [WSL - Control Node]
            | SSH + Ansible
            v
    [EC2 Target - ansible-target-taller2]
     IP: 32.197.217.70
     Apache httpd instalado por Ansible
     HTML y CSS desplegados con Jinja2 templates

---

## Estructura del proyecto

    taller2/
    ├── ansible.cfg
    ├── host.ini
    ├── install_server.yml
    ├── webserver/
    │   ├── tasks/main.yml
    │   ├── templates/index.html.j2
    │   ├── templates/style.css.j2
    │   ├── vars/main.yml
    │   └── handlers/main.yml
    └── update_css/
        ├── tasks/main.yml
        └── templates/style.css.j2

---

## Conceptos clave aplicados

**Roles:** Estructura modular que agrupa tareas, templates, variables y handlers relacionados. Permite reutilizar configuraciones entre proyectos sin duplicar código.

**Jinja2 Templates:** Archivos .j2 con variables {{ variable }} que Ansible reemplaza con valores reales al momento del despliegue. El servidor recibe el archivo final procesado, nunca el template.

**Handlers:** Tareas especiales que solo se ejecutan si una tarea que las notifica realizó un cambio. Aunque múltiples tareas hagan notify, el handler se dispara una sola vez al final.

**Idempotencia:** Segunda ejecución sin cambios — changed=0. Ansible compara el estado actual con el deseado y solo actúa si hay diferencia.

**when condicional:** El rol update_css solo se ejecuta si se pasa -e "update_type=full_update". Sin esa variable, se salta automáticamente.

---

## Ejecución

Deploy inicial:

    ansible-playbook install_server.yml

Actualizar CSS:

    ansible-playbook install_server.yml -e "update_type=full_update"

---

## Resultados

### Deploy inicial — colores originales
![Welcome Taller 2](screenshots/welcometaller2.png)

### update_css ejecutado — colores actualizados
![Welcome Taller 2 Update Colors](screenshots/welcometaller2updateclrs.png)

### PLAY RECAP

    32.197.217.70 : ok=7  changed=5  unreachable=0  failed=0  (primera ejecucion)
    32.197.217.70 : ok=6  changed=0  unreachable=0  failed=0  (idempotencia)
    32.197.217.70 : ok=7  changed=1  unreachable=0  failed=0  (update_type=full_update)

---

## Tecnologías

![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20VPC-FF9900?logo=amazonaws&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-2.20.5-E)
