---
tags:
  - bpd
  - apic
  - a7s
  - analytics
  - job
  - osinit
  - index
---
## Error

![[Pasted image 20261230205740.png]]

![[Pasted image 20261230205744.png]]
![[Pasted image 20261230205720.png]]
![[Pasted image 20261230205712.png]]


## Solución
Sustituyan los valores entre < > por los nombres del ambiente. 

Detener la ingesta. Identifique el StatefulSet de ingestión, registre su número actual de réplicas y escálelo a cero. 

oc get sts 

oc scale sts <ingestion-sts-name> --replicas=0 

Eliminar el índice físico. Ingrese al pod de almacenamiento desde el bastión. 

oc exec -it <storage-pod-name> -- bash 

Dentro del pod, ejecute el comando indicado por IBM y salga de la sesión. 

$CURL_CMD/apic-api-w -X DELETE 

Exit 

Volver a ejecutar osinit. Desde el bastión, identifique y elimine el Job de osinit para que se vuelva a ejecutar. Verifique que el nuevo Job finalice correctamente antes de continuar. 

oc get jobs 

oc delete job <osinit-job-name> 

Restablecer la ingesta. Escale el StatefulSet al número de réplicas registrado en el paso 1. 

oc scale sts <ingestion-sts-name> --replicas=<original-replica-count>