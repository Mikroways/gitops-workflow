# Requerimientos de un despliegue

Como hemos mencionado anteriormente, Helm soporta dependencias. Entonces, surge
la pregunta:
¿por qué no usar dependencias para instalar los requerimientos de un chart? El
inconveniente radica en que el término "requerimientos" es bastante amplio, y
por lo tanto podría generar confusión en relación al contexto especifico al que
nos referimos en esta sección.

Las dependencias de un Helm Chart se instalan en el mismo momento que los
manifiestos del Chart que declara dichas dependencias. Todo se instala de forma
simultánea, por lo que no existe un orden de prioridades entre esos manifiestos.
Un ejemplo claro del tipo de requerimientos al que nos referimos aquí sería una
base de datos que debe existir previo al despliegue del chart. Si aplicamos el
**_patrón de usar un Helm Chart hook_** para correr las migraciones de la base
de datos, este hook será de **post-install** y **post-upgrade**. El hook ya no
bloquea la instalación de la base de datos: el Job corre después de crear los
recursos del chart y de sus dependencias. Sin embargo, la base de datos como
dependencia sigue teniendo problemas:

* La aplicación arranca al mismo tiempo que la base de datos. Hasta que la base
  de datos está lista, la aplicación no puede conectarse.
* Con Helm sin `--wait`, el Job de la migración puede correr antes de que la
  base de datos esté lista. El Job falla o tiene que reintentar.
* La base de datos tiene el ciclo de vida del chart. Si se desinstala el chart,
  o se borra la aplicación de Argo CD, también se borra la base de datos.

Este es un ejemplo de un requerimiento que no podemos resolver dentro del mismo
chart. Debe existir un **momento previo donde desplegar los requerimientos**.
Con las herramientas consideradas por este marco de trabajo, no hay un patrón
que podamos recomendar, porque ninguna nos permite establecer prioridades u
orden de los despliegues. **Proponemos una [solución basada en una serie de
charts](https://github.com/Mikroways/argo-gitops-flow) que resuelven los
requerimientos propios de un despliegue basado en GitOps**. De esta manera se
separan los requerimientos en su propio path, y tenemos mayor control sobre los
mismos.

Además del ejemplo de la base de datos, muchas veces aparecen varios
requerimientos más, como ser [backing services](https://12factor.net/es/backing-services).
Otro ejemplo, es el de los [imagePullSecrets](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/),
que deben existir porque los charts apuntan a un secreto que debe existir
previamente en el namespace del despliegue.

!!! info
    Todos estos escenarios son considerados por este marco.
