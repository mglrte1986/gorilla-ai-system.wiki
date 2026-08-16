## Proceso de Calificación y Enrutamiento

### Objetivo del Módulo
Automatizar la clasificación de los prospectos capturados por **Héctor (Recepcionista IA)** para filtrar y derivar únicamente aquellos con alto potencial de cierre hacia las operaciones de Rodamaster 86.

### Niveles de Calificación (Lead Scoring)
* **Prospectos Fríos:** Leads que buscan información general. Se derivan al canal de nutrición y al *Sembrador de Sueños*.
* **Prospectos Tibios:** Demuestran interés en los entornos de automatización. Reciben información estructurada sobre el *Protocolo GO86*.
* **Prospectos Calientes:** Listos para la toma de decisiones o inversión. Se activan alertas directas para la gestión de cierre.

### Arquitectura de Enrutamiento (n8n / Webhooks)
1. **Captura:** El widget de Héctor recopila datos del usuario en la Landing Page.
2. **Procesamiento:** Un flujo en n8n evalúa las respuestas mediante parámetros lógicos.
3. **Acción:** Registro automático en base de datos y disparo de notificaciones operativas.