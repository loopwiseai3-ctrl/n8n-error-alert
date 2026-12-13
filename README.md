# n8n · Alerta de errores por Telegram + Google Sheets

**Gratis, por [Loopwise](https://loopwise3.uk).** · [English below](#english)

Un workflow de n8n que te avisa **al momento** cuando falla cualquiera de tus automatizaciones, sin esperar a que se queje el cliente.

- 📲 **Telegram:** nombre del workflow, nodo que falló, mensaje de error y enlace directo a la ejecución.
- 📊 **Google Sheets:** cada error queda registrado en la hoja `Errores`, para que veas qué falla más.
- 🔕 **Sin spam:** si el mismo error (mismo workflow, mismo nodo, mismo mensaje) se repite en menos de **10 minutos**, solo avisa una vez.
- Si Telegram o Sheets fallan, el otro sigue funcionando (`Continue On Fail`).

![Flujo](https://img.shields.io/badge/n8n-Error%20Trigger-EA4B71)

## Instalación (1 minuto)

1. Descarga [`error-alert-workflow.json`](./error-alert-workflow.json).
2. En n8n: **Workflows → Import from File**.
3. Nodo **Avisar por Telegram**: elige tu credencial de Telegram (token de @BotFather) y cambia `TU_CHAT_ID` por tu chat ID.
4. Nodo **Registrar en Google Sheets**: elige tu credencial de Google, pega el ID de tu hoja y crea una pestaña llamada `Errores` con estas columnas:
   `fecha | workflow | workflow_id | nodo | error | modo | ejecucion_id | url | texto`
5. **Publica / activa** el workflow (en n8n 2.x un Error Workflow tiene que estar publicado).
6. En cada workflow que quieras vigilar: **Settings → Error Workflow →** elige *Loopwise · Alerta de errores*.

> Para que el enlace a la ejecución funcione, configura `N8N_EDITOR_BASE_URL` (o `WEBHOOK_URL`) con la URL pública de tu n8n.

## Probado

Probado en **n8n 2.49.9** con un workflow que falla a propósito:
- 1.ª ejecución con error → se genera el aviso y se envía a Telegram y Sheets.
- 2.ª y 3.ª ejecución con el mismo error en menos de 10 min → no se repite el aviso.

## Cambiar la ventana anti-repetición

En el nodo **Preparar aviso**, cambia `const VENTANA_MIN = 10;`. El registro de errores vistos se limpia solo pasadas 24 h.

---

## English

**Free, by [Loopwise](https://loopwise3.uk).**

An n8n workflow that alerts you **instantly** when any of your automations fails.

- 📲 **Telegram:** workflow name, failed node, error message and a direct link to the execution.
- 📊 **Google Sheets:** every error is logged in an `Errores` sheet.
- 🔕 **No spam:** the same error (same workflow, node and message) within **10 minutes** alerts only once.
- If Telegram or Sheets fails, the other keeps working (`Continue On Fail`).

### Setup

1. Download [`error-alert-workflow.json`](./error-alert-workflow.json) and import it (**Workflows → Import from File**).
2. **Avisar por Telegram** node: select your Telegram credential and replace `TU_CHAT_ID` with your chat ID.
3. **Registrar en Google Sheets** node: select your Google credential, paste your sheet ID, and create a tab named `Errores` with the columns listed above.
4. **Publish / activate** the workflow (n8n 2.x requires error workflows to be published).
5. In each workflow you want to monitor: **Settings → Error Workflow →** select it.

Tested on **n8n 2.49.9**.

---

¿Necesitas automatizaciones robustas para tu negocio? / Need robust automations? → **[loopwise3.uk](https://loopwise3.uk)** · edwincolina@loopwise3.uk

Licencia / License: MIT
