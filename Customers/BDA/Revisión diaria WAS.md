---
tags:
  - middleware
  - bda
  - was
  - instana
  - cheatsheet
---
# Procedimiento

## 1. Consolas Administrativas

Iniciar sesión con el usuario `wasadmin` en ambas consolas administrativas:

* **Producción (PRODBDAPLATFORM):** [Consola PROD](https://10.91.50.230:9043/ibm/console/login.do?action=secure)
* **Desarrollo (DESABDAPLATFORM):** [Consola DESA](`https://10.91.51.230:9043/ibm/console/login.do?action=secure`)

En cada consola, realizar las siguientes verificaciones:
- **Estado del servidor de aplicación:**
  1. Navegar a ***Servers → Server Types → WebSphere application servers***
  2. Hacer clic en **server1** e ingresar a la pestaña **Runtime**
- **Estado de las aplicaciones:**
  1. Navegar a ****Applications → Application Types → WebSphere enterprise applications***
- **Orígenes de datos (Test Connection):**
  1. Navegar a ****Resources → JDBC → Data sources***
  2. Seleccionar todos los DataSources, hacer clic en **Test connection** y confirmar que todas las pruebas resulten satisfactorias

---

## 2. Monitoreo en Instana
> [!info] Configuración
> Usar **TimeRange = 12h**.  
> Dashboards: [Custom dashboards – Instana (gbmobs-bdapa)](https://gbmobs-bdapa.instana.io/#/customDashboards;query=WAS?timeline.ws=86400000&timeline.to&timeline.fm&timeline.ar=false)
* **Producción:** [Custom dashboard: Dash_JP_WAS_PRODBDAPLATFORM – Instana (gbmobs-bdapa)](https://gbmobs-bdapa.instana.io/#/customDashboards/view;dashboardId=U7DPOellT8eB4dCWDeqs3g?timeline.ws=43200000&timeline.to&timeline.fm&timeline.ar=false)
* **Desarrollo:** [Custom dashboard: Dash_JP_WAS_DESABDAPLATFORM – Instana (gbmobs-bdapa)](https://gbmobs-bdapa.instana.io/#/customDashboards/view;dashboardId=SLyy05_BQQ6TJhd2--takQ?timeline.ws=43200000&timeline.to&timeline.fm&timeline.ar=false)

---

## 3. Revisión de Visor de Eventos y Logs de WAS

Conectarse por **Escritorio Remoto (RDP)** a los servidores `10.91.50.230` (Producción) y `10.91.51.230` (Desarrollo):

- **Visor de Eventos de Windows:**
  1. Abrir el *Event Viewer* (`eventvwr.msc`) y seleccionar **Event Viewer (Local)**.
  2. Revisar la tabla *Summary of Administrative Events* (última hora, 24 horas y 7 días) para validar los contadores de **Critical**, **Error** y **Warning** a nivel de sistema operativo.
- **Análisis de Logs de WAS:**
  1. Ejecutar el script de análisis de logs de WAS filtrado por la fecha actual (o revisar manualmente en `C:\Program Files\IBM\WebSphere\AppServer\profiles\AppSrv01\logs\server1\` y la carpeta `ffdc`).
  2. Revisar el resumen por categoría:
     * Errores JVM IBM
     * Errores Generales
     * Conexiones y Pool
     * Warnings Relevantes
     * OutOfMemory / StackOverflow
     * Timeouts y Retrasos
     * Hung Threads
     * FFDC (First Failure)
     * Transacciones y XA
     * Clases y Librerías
  3. Distinguir entre alertas conocidas (ej. tokens LTPA caducados `SECJ0371W` o avisos de `TLSv1` en Desarrollo) y errores críticos de aplicación.

---

## 4. Validación de Contingencia

- **Prueba de Contingencia:**
  1. Intentar conexión por **Escritorio Remoto (RDP)** al servidor *PROBDAPlatform* (`10.91.51.134`)
  2. Si el servidor continúa inactivo/apagado, tomar captura de pantalla del aviso de error de RDP para documentarlo en el informe
