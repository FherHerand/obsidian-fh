---
tags:
  - middleware
  - mq
  - instana
  - ibm-i
  - cheatsheet
  - as400
  - bda
---
# Procedimiento
📸: Siempre tomar nuevo screenshot con fecha/hora visible

## 1. QM

* **Login > `wrkmqm`** 📸
* **Opciones de QM:**

	|Opción| Función  |
	| --- | --- |
	| 8   | Estado   |
	| 18  | Colas    |
	| 20  | Canales  |
	| 22  | Trabajos 📸 |
	| 27  | Listeners |
	| 23  | Logs 📸 (ver Nota) |
	
> [!info] Nota
> *Opción **5** en **AMQERR01.LOG** para visualizarlo
> *Presionar tecla **b** para ir al final del archivo* y tomar captura

> [!tip] Atajos de Navegación
> * **Mostrar más teclas:** `Shift + Fn + F12` y `Shift + Fn + F11`
> * **Regresar:** `Fn + F12`
> * **Salir:** `Fn + F3`

---
## 2. Sistema Operativo

* Versión MQ 📸: `QMQM/DSPMQMVER`
* Estado del sistema 📸: `WRKSYSSTS`
* *[Aplica si hay un mensaje de "receptores diarios que pueden eliminarse" en los logs]*
	* Analizar Biblioteca del QM 📸:
		```
		DSPLIB QMBDA.TELL
		WRKJRNA JRN(QMBDA.TELL/AMQAJRN) + Shift Fn* F3
		```
* *[**CONTN** only]*
	* Respaldo de Configuraciones y réplica activa📸: 
		```
		RUNQRY QRYFILE((MQBKBDA/QMQSC MQWED2))
		```
	* Listar sincronización de respaldos 📸:
		```
		qsh
		ls -ltr /QSYS.LIB/MQBKBDA.LIB/QMQSC.FILE
		```
---
## 3. Monitoreo en Instana

> [!info] Configuración
> Usar **TimeRange = 24h**.  
> Dashboards:
> - [Custom dashboards – Instana (gbmobs-bdapa)](https://gbmobs-bdapa.instana.io/#/customDashboards;query=MQ?timeline.ws=86400000&timeline.to&timeline.fm&timeline.ar=false)
> - [Explore – Infrastructure – Analytics – Instana (gbmobs-bdapa)](https://gbmobs-bdapa.instana.io/#/explore;group=\(\)~;type=ibmIOs;dataSource=infrastructure;groupBy=!~;tagFilterExpression=!~;order=\(by~label~direction~DESC\)~;query?timeline.ws=86400000&timeline.to&timeline.fm&timeline.ar=false)

* **Producción:**
	* [Custom dashboard: Dash_JP_MQ_PRODBDA – Instana (gbmobs-bdapa)](https://gbmobs-bdapa.instana.io/#/customDashboards/view;dashboardId=xoWQsJtnTnm9qVUJemsKtA?timeline.ws=86400000&timeline.to&timeline.fm&timeline.ar=false)
	* [IBM i: IBM i @BDAPRODN.BDA – Infrastructure – Instana (gbmobs-bdapa)](https://gbmobs-bdapa.instana.io/#/physical/dashboard?timeline.ws=86400000&timeline.to&timeline.fm&timeline.ar=false&snapshotId=FTeO7sXRPRqupbM0sR8NPlMbKtU)
* **Desarrollo:**
	* [Custom dashboard: Dash_JP_MQ_DESABDA – Instana (gbmobs-bdapa)](https://gbmobs-bdapa.instana.io/#/customDashboards/view;dashboardId=tXZSpNEVQEWkwQI2SmCc-g?timeline.ws=86400000&timeline.to&timeline.fm&timeline.ar=false)
	* [IBM i: IBM i @BDADESA.BDA – Infrastructure – Instana (gbmobs-bdapa)](https://gbmobs-bdapa.instana.io/#/physical/dashboard?timeline.ws=86400000&timeline.to&timeline.fm&timeline.ar=false&snapshotId=KLEj1VHtCUMCftPxwpGS_Lxq7uM)
* **Contingencia:**
	* [Custom dashboard: Dash_FH_MQ_CONTNBDA – Instana (gbmobs-bdapa)](https://gbmobs-bdapa.instana.io/#/customDashboards/view;dashboardId=ZBW-5rKuSqmCLXoIGSqEhw?timeline.ws=86400000&timeline.to&timeline.fm&timeline.ar=false)
	* [IBM i: IBM i @BDACONTN.BDA – Infrastructure – Instana (gbmobs-bdapa)](https://gbmobs-bdapa.instana.io/#/physical/dashboard?timeline.ws=86400000&timeline.to&timeline.fm&timeline.ar=false&snapshotId=ABYrIFWLuyULlr0DZ-o8ZqdF8ZI)

---
## 4. Replicación (solo CONTN)

- Listar sincronización de respaldos 📸:
	```
		qsh
		ls -ltr /QSYS.LIB/MQBKBDA.LIB/QMQSC.FILE
	```
* Respaldo de Configuraciones y réplica activa📸: 
	```
		RUNQRY QRYFILE((MQBKBDA/QMQSC <filename>))
	```
> [!info] Nota
>Para *\<filename\>* utilizar el nombre del archivo (sin extensión) más reciente del primer comando.
>Por ejemplo: RUNQRY QRYFILE((MQBKBDA/QMQSC ***MQTUE1***))
	