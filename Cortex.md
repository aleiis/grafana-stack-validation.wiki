Cortex es un sistema de almacenamiento de series temporales de alto rendimiento y multi-tenant. Permite almacenar, indexar y consultar métricas. Se trata de una implementación de la API de Prometheus que permite almacenar métricas en un almacenamiento de series temporales distribuido.

Esta sección se centra en explicar el proceso de configuración y la recolección e ingesta de métricas, ya que toda la información sobre los módulos y la implementación de Cortex se puede encontrar en su documentación oficial: [https://cortexmetrics.io/](https://cortexmetrics.io/)

## Recolección e ingesta de datos

La recolección e ingesta de datos con **Cortex** comienza con la configuración de los **clientes** que envían las métricas y logs hacia Cortex. En nuestro caso, estos clientes son los agentes que van a recopilar métricas sobre los servicios que queremos monitorizar: **cAdvisor** y **MySQL Server Exporter**.

Por un lado, cAdvisor recopila métricas sobre los contenedores que tenemos corriendo sobre Docker y las expone en el puerto 8080. Por otro lado, MySQL Server Exporter recopila métricas sobre el rendimiento de la base de datos accediendo a ella con un usuario específico con algunos permisos especiales y las expone en el puerto 9104.

Una vez tenemos los agentes configurados, se debe configurar **Prometheus** para que haga scraping de estas métricas en los puertos mencionados y las envíe a **Cortex**. Para lograr esto hay que especificar en el YAML de configuración de Prometheus los endpoints HTTP de los que debe hacer scraping y el endpoint HTTP de Cortex donde debe enviar los datos utilizando el protocolo **remote write** de Prometheus.

Dentro de Cortex, los datos recogidos son procesados, almacenados e indexados de forma eficiente en una base de datos distribuida diseñada para gestionar grandes volúmenes de métricas de manera eficiente. Si queremos consultar métricas almacenadas en Cortex podermos hacerlo utilizando PromQL sobre el endpoint `/prometheus`.

## Configuración

### cAdvisor

No es necesario configurar manualmente cAdvisor para cada contenedor, ya tiene acceso a todo el sistema Docker. Para ello, lo único que hay que hacer es garantizarle acceso a ciertos volúmenes especificados en su documentación. 

```
docker run
--volume=/:/rootfs:ro
--volume=/var/run:/var/run:rw
--volume=/sys/fs/cgroup/cpu,cpuacct:/sys/fs/cgroup/cpuacct,cpu
--volume=/var/lib/docker/:/var/lib/docker:ro
--publish=8080:8080
--detach=true
--name=cadvisor
--privileged=true
google/cadvisor:latest
```

Además, cAdvisor expone una web UI en su puerto:

`
http://<hostname>:<port>/
`

Más información en su repositorio de GitHub: [https://github.com/google/cadvisor](https://github.com/google/cadvisor)

### MySQL Server Exporter