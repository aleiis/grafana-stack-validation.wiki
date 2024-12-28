Loki es un sistema de almacenamiento y consulta de logs altamente eficiente y distribuido. Loki está diseñado para trabajar con logs en grandes volúmenes sin requerir un índice pesado, lo que lo hace más eficiente y escalable. Este sistema permite almacenar, indexar y consultar logs de aplicaciones, servicios y sistemas de manera centralizada. Loki puede integrar logs con métricas a través de labels compartidas, lo que facilita correlacionar logs con las métricas de Prometheus.

En esta sección se explica el proceso de configuración y la recolección e ingesta de logs en Loki. La documentación tecnica de Loki puede encontrarse en su sitio oficial: [https://grafana.com/docs/loki/latest/](https://grafana.com/docs/loki/latest/)

## Captura y rotación de logs

La captura de logs depende del entorno en el que estén corriendo nuestras aplicaciones. En este caso nuestros servicios están corriendo sobre Docker. La mejor forma de manejar los logs para aplicaciones que se van a ejecutar en un contenedor de Docker es enviar los logs a `stdout` (en vez de a un fichero) para que sea Docker quien los gestione. Este patrón podemos observarlo en la mayoría de aplicaciones para contenedores. 

Docker gestionará los logs de una forma u otra dependiendo del _logging driver_ que tengamos configurado. Es importante que el _logging driver_ configurado soporte _log rotation_ para evitar que los ficheros de logs que mantiene Docker crezcan demasiado y ocupen todo el espacio en disco. Por defecto, Docker usa `json-file` como _logging driver_, que cachea internamente los logs de los contenedores en formato JSON. Sin embargo, `json-file` no tiene habilitada la rotación de logs por defecto, además de que el formato JSON puede suponer una sobrecarga innecesaria. Docker mantiene `json-file` (sin rotación de logs) como predeterminado para mantener la compatibilidad con versiones anteriores de Docker y para situaciones en las que Docker se utiliza como runtime para Kubernetes.

Una opción es mantener `json-file` como driver y ponerle un valor adecuado a estas dos opciones que tiene el driver `json-file`:

* `max-size`: El tamaño máximo del log antes de que se rote. Es un entero positivo seguido de un modificador que representa la unidad de medida ('k', 'm' o 'g'). Por defecto es -1 (ilimitado).

* `max-file`: El número máximo de archivos de log que pueden estar presentes. Si al rotar los logs se crean archivos en exceso, el archivo más antiguo se elimina. Solo es efectivo cuando también se establece `max-size`. Es un entero positivo. Por defecto es 1.

Otra opción es cambiar el driver a `local`, que utiliza un formato propio para minimizar el overhead y rota los logs de forma predeterminada. Este driver es el que se recomienda en la documentación de Docker. También admite la opción `max-file`.

Para configurar Docker para que use un driver específico por defecto, cambia el valor de `log-driver` al driver que quieras utilizar en el archivo de configuración `daemon.json`.

Si quieres modificar el driver para un contenedor en concreto dentro de tu fichero `docker-compose.yaml` añade la sección `logging`. Por ejemplo:

```
logging:
  driver: "json-file"
  options:
    max-size: "50m"  
    max-file: "3"
```

Más información sobre los drivers de logging de Docker: [https://docs.docker.com/engine/logging/configure/](https://docs.docker.com/engine/logging/configure/)

## Recolección e ingesta de logs

Grafana Alloy nos permite recolectar todos los logs que almacena Docker, procesarlos y enviarlos a Loki. Grafana Alloy tiene una arquitectura basada en componentes que puedes acoplar como mejor necesites para gestionar el flujo de datos de observabilidad entre distintos servicios. Tanto los componentes que queremos utilizar como su comportamiento se define en un YAML de configuración. 

Loki recibe los logs enviados por Grafana Alloy para después ser procesados, almacenados e indexados de forma eficiente en una base de datos distribuida diseñada para gestionar grandes volúmenes de logs de manera eficiente. Si queremos consultar métricas almacenadas en Cortex podermos hacerlo utilizando [LogQL](https://grafana.com/docs/loki/latest/query/).

## Configuración



