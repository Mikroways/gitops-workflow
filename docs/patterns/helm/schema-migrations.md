# Migraciones de esquemas de Bases de Datos

Los datos han sido relegados a un segundo plano en el mundo de los contenedores,
debido a que otros aspectos se han considerado más importantes en esta
infraestructura.
En un principio, esto fue porque las primeras cargas de trabajo que se
desplegaban en clusters de contenedores eran aplicaciones sin estado y por
tanto, muy fácilmente reinstanciables en cualquier nodo del cluster.

Cuando se desarrollan aplicaciones que dependen de un motor relacional, no
debemos dejar de pensar en cómo es que se versionan los cambios que deben
aplicarse a la base de datos. Esto nos permite determinar qué migración de la
base de datos debe aplicarse en una versión específica del código. Si bien el
uso de [schema migrations](https://en.wikipedia.org/wiki/Schema_migration) es
muy útil en ambientes de desarrollo para poder avanzar o retroceder en el
tiempo la estructura de una base de datos, en producción tiene sus beneficios a
costa de algunas restricciones o consideraciones que no deben obviarse:

* Al avanzar una versión de un producto, puede ser necesario aplicar un parche a
  la base de datos. Si trabajamos en kuberentes, el despliegue puede tener una
escala mayor a 1 y utilizar una estrategia de [rolling
update](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy).
Esto podría llevar a las siguientes situaciones:
  * Durante el proceso de actualización, algunos pods ejecutarán la nueva
    versión del software mientras que otros todavía utilizarán la versión
anterior.
  * Varios pods con la nueva versión podrían iniciarse simultáneamente,
    y dependiendo de la implementación, puede que intenten correr las mismas
 migraciones sobre la misma base de datos en simultaneo.
* Por otro lado, al revertir a una versión anterior del producto, la base de
  datos puede quedar con un parche aplicado que no debe interferir con las
versiones anteriores de los pods en ejecución.

De lo antes mencionado, vemos que los parches pueden utilizar migraciones que
ofrecen los frameworks de desarrollo, pero incluso existiendo la herramienta,
debe considerarse de qué forma se aplicará la misma:

* No debe realizarse migraciones destructivas. Si se elimina físicamente una
  columna de una tabla, probablemente las versiones viejas de producto que
  durante el upgrade quedan funcionales podrían comenzar a fallar. Se recomienda
  realizar modificaciones lógicas.
* Los cambios siempre deben pensarse compatibles entre versiones inmediatas.
  Esto debe permitir el funcionamiento de nuevos modelos de datos con versiones
  inmediatamente anteriores y viceversa.
* El uso de binary logs permite pensar en point in time recovery, al
  registrar todas las operaciones realizadas en la base de datos en un formato
binario, lo que facilita la replicación y recuperación de datos en caso de
fallos.

Con las premisas antes mencionadas, surge además el problema del momento y forma
de aplicar las migraciones. Considerando que el despliegue podría estar
escalado a más de una instancia, entonces podrían aparecer simultáneamente varias
versiones nuevas de producto. Debido que frecuentemente se utilizan
[**initContainers**](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
para aplicar las migraciones, queremos acá hacer un paréntesis para analizar
este escenario. Si se da situación entonces de un **Deployment** con escala
mayor a uno, probablemente varios pods (el 25% por defecto), arrancarán en
simultáneo. Podría suceder que este inicio ejecute entonces las mismas
migraciones de forma simultánea, llevando la base de datos a algún estado no
deseado. Por esta razón, creemos que el uso de initContainers para correr las
migraciones es un **antipatrón**.

Proponemos entonces, utilizar una característica de Helm, que permite manipular
estos escenarios de una forma más ordenada. Es a través de los [Helm Chart hooks](https://helm.sh/docs/topics/charts_hooks/).
Con ellos, podemos crear manifiestos durante etapas propias del despliegue,
previas y posteriores a los eventos de install, delete, upgrade y rollback. De
esta forma, podemos utilizar un hook `post-install,post-upgrade` para disparar
un Job que corra las migraciones una única vez por despliegue. Por esta razón,
creemos que el uso de **Helm Chart Hooks es un patrón** a considerar para
aplicar migraciones de bases de datos.

## Por qué `post-install` y `post-upgrade`

El Job usa la ServiceAccount, el ConfigMap y el Secret del chart. Por eso corre
después de crear o actualizar los recursos del chart:

* Con `pre-install`, en la primera instalación esos recursos todavía no
  existen. El pod del Job no se crea, y el install queda esperando hasta el
  timeout.
* Con Argo CD, `pre-install` y `pre-upgrade` se convierten en `PreSync`. Esta
  fase corre antes de crear cualquier recurso del chart. Por eso el primer sync
  se cuelga.
* Con `pre-upgrade`, el Job lee los valores anteriores del ConfigMap y del
  Secret, porque corre antes de que se actualicen.
* Argo CD no distingue una instalación de un upgrade. Convierte
  `post-install` y `post-upgrade` en `PostSync`, que corre en cada sync.

La anotación queda así:

```yaml
annotations:
  "helm.sh/hook": post-install,post-upgrade
  "helm.sh/hook-weight": "-5"
  "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
```

!!! warning "El costo: la versión nueva arranca antes de la migración"
    Con un hook `post-*`, los pods de la versión nueva arrancan antes de que
    corra la migración. Con Argo CD, `PostSync` corre cuando los pods nuevos
    ya están Ready. Con Helm, el Job puede correr mientras los pods nuevos
    todavía arrancan, salvo que uses `--wait`. Si la migración falla, la
    versión nueva queda desplegada con el esquema anterior. Por eso la versión
    nueva tiene que funcionar con el esquema anterior, y la readiness no
    consulta el esquema. Es la regla de migraciones compatibles entre
    versiones consecutivas de esta página.

El [marco técnico de contenedores de Mikroways](https://gitlab.com/mikroways/documentacion/marcos-tecnicos/marco-tecnico-contenedores)
tiene el Job completo, en `docs/especificaciones-tecnicas/helm/hooks.md`.
