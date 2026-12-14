# TD Exam Final · Práctica de despliegue

## Instrucciones generales

- Realiza la práctica individualmente en el proyecto de Google Cloud asignado.
- Usa el código y las plantillas del repositorio. Conserva lo que ya funciona.
- Entrega los archivos utilizados y evidencia del resultado de cada reto.

## Challenge 1 · Prepara el clúster

Crea con Terraform u OpenTofu un clúster GKE zonal con dos nodos `e2-small` en la red `default`. Usa el proyecto y la zona autorizados. Comprueba que los nodos estén disponibles.

## Challenge 2 · Publica las imágenes

Construye las imágenes de los servicios `web` y `storage` a partir de sus Dockerfiles y publícalas en un registro del proyecto. Usa esas imágenes en los retos siguientes.

## Challenge 3 · Pon la web en marcha

Despliega dos réplicas del servicio web y publícalo en el puerto **80**, accesible desde Internet. Configura la sonda de vida para que compruebe el estado de la aplicación. Abre la dirección pública y verifica que aparece el formulario.

## Challenge 4 · Guarda las frases

Despliega dos réplicas del servicio de almacenamiento. Cada réplica debe tener identidad estable y **1 GiB de almacenamiento persistente propio**. El servicio de almacenamiento debe quedar accesible desde el clúster.

Conecta el formulario con el almacenamiento. Envía una frase de dos palabras y otra de tres. Comprueba que se guardan en réplicas distintas.

## Challenge 5 · Comprueba la persistencia

Reemplaza uno de los Pods de almacenamiento. Comprueba que recupera su identidad y que la frase guardada antes del reemplazo sigue disponible.

## Challenge 6 · Automatiza el despliegue

Completa GitHub Actions para construir y publicar ambas imágenes y desplegar los recursos de Kubernetes en el clúster ya creado. Usa el secreto `GCP_SA_KEY`. Un push a la rama que uses para la práctica debe disparar el despliegue. Cambia un texto visible del formulario y comprueba que el cambio llega a la web.
