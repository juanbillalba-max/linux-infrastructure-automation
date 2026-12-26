# Implementación y automatización de infraestructura Linux

**Proyecto académico grupal · ISTEA · Laboratorio de Redes y Servidores I · 2026**

Diseño, despliegue y documentación de una infraestructura cliente-servidor basada en Debian 13 que simula los servicios tecnológicos de un cibercafé. El proyecto combina virtualización, administración de servidores Linux, automatización de configuraciones y gestión de respaldos.

**Resultado principal:** integración funcional de cuatro servidores Linux y un cliente Windows, con despliegues estandarizados y copias de seguridad programadas con rotación de cinco respaldos.

## Contexto y objetivos

El escenario requería que una aplicación web, una base de datos y servicios de red y archivos operaran de forma integrada, evitando concentrar todas las responsabilidades en un único servidor. Además, era necesario facilitar la reconstrucción del laboratorio y proteger la información ante posibles fallos.

El equipo diseñó una solución distribuida y reproducible, utilizando una imagen base común y scripts de configuración.

## Arquitectura

La infraestructura utiliza una red interna de Oracle VirtualBox para la comunicación privada entre las máquinas virtuales. Los servidores disponen también de una interfaz NAT para instalar paquetes y dependencias; el cliente Windows opera únicamente en la red interna.

```mermaid
flowchart LR
    subgraph LAN["Red interna VirtualBox"]
        WIN["ciber-win · Windows"]
        WEB["ciber-web · PHP"]
        DB["ciber-db · Base de datos"]
        DHCP["ciber-dhcp · DHCP"]
        FILES["ciber-files · Samba / FTP"]
    end
    WIN -->|HTTP| WEB
    WIN -->|SMB| FILES
    DHCP -->|Configuración IP| WIN
    WEB -->|Consultas SQL| DB
    WEB -->|Backups FTP| FILES
```

| Máquina virtual | Sistema / rol | Función |
| --- | --- | --- |
| ciber-db | Debian 13 · Base de datos | Centralizar los datos de la aplicación |
| ciber-web | Debian 13 · Servidor web | Alojar la aplicación PHP y generar respaldos |
| ciber-dhcp | Debian 13 · DHCP | Asignar direcciones IP automáticamente |
| ciber-files | Debian 13 · Samba y FTP | Compartir archivos con Windows y recibir respaldos |
| ciber-win | Windows · Cliente | Validar conectividad y acceso a los servicios |

## Implementación y resultados

| Necesidad / problema | Acción del equipo | Resultado |
| --- | --- | --- |
| Evitar configuraciones inconsistentes entre servidores | Clonación de una Golden Image de Debian 13 con dependencias comunes | Base homogénea para las cuatro máquinas Linux |
| Reducir la configuración manual y facilitar el redespliegue | Scripts Bash por rol, versionados en GitHub | Instalación y configuración de servicios de forma reproducible, con menor intervención manual |
| Integrar servicios Linux y estaciones Windows | Red interna, DHCP, aplicación PHP y recursos Samba con autenticación | Acceso a la web y lectura/escritura de archivos desde el cliente Windows |
| Limitar la pérdida de información ante fallos | Automatización de copias de la aplicación y la base de datos mediante Bash, Cron y FTP | Respaldos centralizados en un servidor independiente y rotación de hasta cinco copias |

## Automatización de respaldos

El script de respaldo se ejecuta desde el servidor web y realiza el siguiente flujo:

1. Copia los archivos de la aplicación y genera un volcado SQL de la base de datos.
2. Comprime ambos respaldos en un archivo `.tar.gz`.
3. Transfiere el archivo al servidor de archivos por FTP.
4. Aplica una rotación circular de cinco posiciones; a partir de la sexta ejecución se reutiliza la primera posición.
5. Cron programa la ejecución diaria a las 23:30 y registra la salida en un archivo de log.

```mermaid
flowchart LR
    A["Cron"] --> B["Script Bash"]
    W["Archivos web"] --> B
    D["Dump SQL"] --> B
    B --> C["Archivo tar.gz"]
    C -->|FTP| S["Servidor de archivos"]
    S --> R["Rotación de 5 respaldos"]
```

Se verificaron la generación y transferencia de archivos, la reutilización de las posiciones de respaldo y la inspección del contenido comprimido. No se documentó una restauración integral de la aplicación y la base de datos en un servidor nuevo.

## Resolución de incidencias y validación

Durante la implementación, el equipo revisó permisos y autenticación en los servicios de archivos, el estado de los servicios y la consistencia de los respaldos. La validación incluyó:

- Asignación DHCP correcta en el cliente Windows mediante `ipconfig /all`.
- Acceso a la aplicación web desde el anfitrión y el cliente Windows.
- Mapeo de una unidad de red Samba y comprobación de lectura y escritura.
- Comprobación del estado del servicio DHCP mediante `systemctl`.
- Revisión de la tarea programada de Cron, transferencia de respaldos y contenido del volcado SQL.

## Tecnologías utilizadas

| Tecnología | Aplicación en el proyecto |
| --- | --- |
| Debian 13 y Oracle VirtualBox | Administración de servidores virtuales, clonación y redes internas |
| Bash y Git/GitHub | Despliegue automatizado y versionado de scripts |
| PHP y base de datos SQL | Aplicación web y persistencia de datos |
| DHCP | Asignación dinámica de parámetros de red |
| Samba y FTP | Interoperabilidad con Windows y almacenamiento de respaldos |
| Cron, tar y gzip | Programación y compresión de copias de seguridad |
| SSH y sudo | Administración remota, puerto personalizado en el laboratorio y gestión de privilegios |

## Documentación técnica

El informe original **Laboratorio "Ciber-Dioses" — Documentación Técnica, versión 1.0** detalla la topología, la Golden Image, los procedimientos de despliegue, los scripts, las pruebas realizadas y la estrategia de respaldos.

Este repositorio de portfolio contiene por el momento el resumen técnico; los scripts grupales y el informe no están adjuntos.

## Mejoras futuras

- Sustituir FTP por SFTP u otro mecanismo de transferencia cifrado.
- Incorporar autenticación SSH mediante claves y revisar la gestión de secretos.
- Verificar la restauración completa de la aplicación y de la base de datos.
- Validar el nuevo respaldo antes de eliminar el anterior y añadir notificaciones de fallos.
- Incorporar pruebas automatizadas de despliegue y monitoreo de servicios.

## Equipo y participación

Proyecto desarrollado de manera colaborativa por el equipo **Ciber-Dioses**:

- Alejandro Fabian Conde
- Ignacio Ezequiel Mera
- Javier Ivan Castillo
- **Juan Cruz Billalba**

La responsabilidad de cada tarea individual no se detalla en el informe; los resultados de implementación se atribuyen al equipo.

> Proyecto académico en entorno virtualizado. La configuración de laboratorio no debe emplearse directamente en producción.
