# Hipótesis y Experimentos — CitaSalud

> Generado el 2026-06-18 · Fuentes: `mvp-canvas.md`, `requisitos.md`, `evidence-map.json`

---

## Cadena output → outcome → impact

```mermaid
flowchart LR
  classDef out fill:#1A4E8A,color:#fff,stroke:#123A68;
  classDef oc fill:#3E6FA6,color:#fff,stroke:#123A68;
  classDef im fill:#E89B0C,color:#0E1A26,stroke:#9A6605;
  O["Output\nAgendamiento online 24/7\n+ recordatorios WhatsApp\n+ agenda digital"]:::out --> C["Outcome\nPacientes agendan sin llamar\nRecepcionista abandona cuaderno\nNo-shows con aviso previo"]:::oc --> I["Impact\nInasistencias ≤ 8 %\nal mes 3"]:::im
```

Las hipótesis abajo son los **puentes** entre el output (lo que construimos) y el outcome (el comportamiento que debe cambiar). Si un supuesto falla, la cadena se corta antes de producir impacto.

---

## Orden de prioridad por riesgo

| # | Hipótesis | Riesgo | Experimento | Caja de tiempo |
|---|---|---|---|---|
| H-01 | Pacientes usan WhatsApp activamente | 🔴 Alto | Broadcast + entrevistas | 1 semana · $0 |
| H-02 | Recepcionista abandona cuaderno/Excel desde el día 1 | 🔴 Alto | Piloto Mago de Oz · Google Sheets | 1 semana · $0 |
| H-03 | Costo de API WhatsApp Business es asumible | 🟡 Medio | Desk research + entrevista de volumen | 3 días · $0 |
| H-04 | Médico mantiene bloqueos de agenda al día | 🟡 Medio | Piloto Google Calendar · 2 semanas | 2 semanas · $0 |

---

### [H-01] Adopción de WhatsApp por la base de pacientes — riesgo: alto

```mermaid
flowchart TD
  classDef test fill:#F6E2DD,stroke:#B3402F,color:#0E1A26;
  classDef ok fill:#E3F1E8,stroke:#2E7D52,color:#0E1A26;
  classDef no fill:#F6E2DD,stroke:#B3402F,color:#0E1A26;
  H["H-01\nBroadcast WhatsApp a 30 pacientes\n7 días · $0"]:::test
  H -->|"≥70 % responden o interactúan"| K["Perseverar\nWhatsApp como canal principal en el MVP"]:::ok
  H -->|"< 70 % responden"| V["Pivotar\nSMS o flujo mixto\nWhatsApp + llamada de confirmación"]:::no
```

- **Supuesto a probar:** La mayoría de los pacientes actuales de la clínica tiene WhatsApp activo y lo usa habitualmente, de modo que los recordatorios por ese canal serán efectivos.
- **Hipótesis:** Creemos que ≥70 % de los pacientes recurrentes de la clínica interactuará con recordatorios enviados por WhatsApp si les enviamos un mensaje de prueba con su consentimiento, porque J. en `paciente.md` lo prefiere pero representa solo el segmento más joven y digital de la base.
- **Señal medible:** Tasa de respuesta o interacción de los pacientes ante un mensaje de WhatsApp de prueba dentro de los primeros 7 días.
- **Criterio de éxito:** ≥70 % de los 30 pacientes contactados responde o interactúa con el mensaje dentro de 7 días del envío.
- **Experimento:** Broadcast de WhatsApp + entrevistas dirigidas. Enviar un mensaje de confirmación de cita de prueba a una muestra de 30 pacientes recurrentes (con su consentimiento), usando el WhatsApp personal de la recepcionista; medir tasa de respuesta en 7 días. Complementar con 5 entrevistas de 10 min a pacientes de distintos rangos de edad para identificar barreras digitales.
- **Caja de tiempo/costo:** 1 semana · costo $0 (WhatsApp personal de la recepcionista; sin API de pago).
- **Regla de decisión:** Si pasa (≥70 % responden) → usar WhatsApp como canal principal en el MVP. Si falla (<70 %) → evaluar canal alternativo (SMS o llamada de voz) o flujo mixto antes de comprometer la arquitectura al canal.

---

### [H-02] Abandono completo del cuaderno y Excel por la recepcionista — riesgo: alto

```mermaid
flowchart TD
  classDef test fill:#F6E2DD,stroke:#B3402F,color:#0E1A26;
  classDef ok fill:#E3F1E8,stroke:#2E7D52,color:#0E1A26;
  classDef no fill:#F6E2DD,stroke:#B3402F,color:#0E1A26;
  H["H-02\nPiloto Mago de Oz\nGoogle Sheets · 5 días hábiles"]:::test
  H -->|"≥95 % citas solo en sistema"| K["Perseverar\nConstruir flujo de recepcionista con confianza"]:::ok
  H -->|"< 95 % citas en sistema"| V["Pivotar\nRediseñar flujo o agregar\nalerta de inconsistencia"]:::no
```

- **Supuesto a probar:** La recepcionista M. dejará de usar el cuaderno y el Excel desde el primer día de adopción del sistema digital, sin uso paralelo que reintroduzca dobles reservas.
- **Hipótesis:** Creemos que M. (recepcionista) registrará ≥95 % de las citas nuevas exclusivamente en el sistema digital si se le provee de un flujo simple y accesible desde su puesto de trabajo, porque cualquier registro paralelo en papel o Excel neutralizaría la capacidad del sistema de prevenir dobles reservas — el dolor central que el MVP promete eliminar.
- **Señal medible:** Porcentaje de citas nuevas registradas únicamente en el sistema digital durante los primeros 5 días hábiles de operación (sin aparición paralela en cuaderno o Excel).
- **Criterio de éxito:** ≥95 % de las citas nuevas en los primeros 5 días hábiles se registran solo en el sistema digital.
- **Experimento:** Piloto Mago de Oz de 1 semana: reemplazar el cuaderno con una planilla de Google Sheets compartida en tiempo real (que simula el sistema sin construirlo). Al final de los 5 días, auditar cuántas citas pasaron solo por la hoja vs. cuántas aparecieron también en papel o en el Excel anterior.
- **Caja de tiempo/costo:** 1 semana · costo $0 (Google Sheets gratuito; 2-3 h de preparación de la hoja).
- **Regla de decisión:** Si pasa (≥95 % en sistema) → construir el flujo de recepcionista con confianza en la adopción. Si falla (<95 %) → identificar la fricción que devuelve al cuaderno (lentitud, falta de acceso al dispositivo, hábito) y rediseñar el flujo o agregar una alerta que detecte inconsistencias antes de construir.

---

### [H-03] Costo de la API de WhatsApp Business asumible por la clínica — riesgo: medio

```mermaid
flowchart TD
  classDef test fill:#F6E3BC,stroke:#9A6605,color:#0E1A26;
  classDef ok fill:#E3F1E8,stroke:#2E7D52,color:#0E1A26;
  classDef no fill:#F6E2DD,stroke:#B3402F,color:#0E1A26;
  H["H-03\nDesk research + entrevista\n3 días · $0"]:::test
  H -->|"Costo ≤5 % ingresos o ≤30 USD/mes"| K["Perseverar\nAPI WhatsApp Business"]:::ok
  H -->|"Costo alto"| V["Pivotar\nSMS o proveedor de\nmenor costo (WATI / Twilio)"]:::no
```

- **Supuesto a probar:** El costo mensual de la API de WhatsApp Business (Meta) para el volumen de recordatorios de la clínica es asumible para una clínica pequeña.
- **Hipótesis:** Creemos que el costo mensual de la API de WhatsApp Business será ≤5 % de los ingresos mensuales de la clínica si calculamos el gasto basado en el volumen real de citas, porque el precio de Meta es por conversación iniciada y una clínica pequeña tiene un volumen acotado de pacientes mensuales.
- **Señal medible:** Costo mensual proyectado de la API de WhatsApp Business expresado como porcentaje de los ingresos mensuales estimados de la clínica.
- **Criterio de éxito:** El costo mensual calculado es ≤5 % de los ingresos mensuales de la clínica O ≤30 USD/mes, evaluado antes de comprometer la arquitectura al canal.
- **Experimento:** Desk research + entrevista de 20 min con la médico o recepcionista para obtener el volumen de citas mensual y el ingreso aproximado. Calcular el costo usando la tabla de precios publicada por Meta para LatAm. Comparar con alternativas: Twilio SMS, WATI, email.
- **Caja de tiempo/costo:** 2-3 días · costo $0 (desk research; entrevista interna).
- **Regla de decisión:** Si pasa (≤5 % ingresos o ≤30 USD/mes) → comprometer la arquitectura al canal WhatsApp Business. Si falla (costo alto) → evaluar proveedor SMS de menor costo (Twilio) o plataformas de WhatsApp Business de terceros (WATI) con planes accesibles para bajo volumen.

---

### [H-04] La médico mantiene su disponibilidad y bloqueos al día — riesgo: medio

```mermaid
flowchart TD
  classDef test fill:#F6E3BC,stroke:#9A6605,color:#0E1A26;
  classDef ok fill:#E3F1E8,stroke:#2E7D52,color:#0E1A26;
  classDef no fill:#F6E2DD,stroke:#B3402F,color:#0E1A26;
  H["H-04\nPiloto Google Calendar\nDra. S. · 2 semanas"]:::test
  H -->|"≥90 % bloqueos dentro de 2 h"| K["Perseverar\nAuto-gestión de la médico sin fallback"]:::ok
  H -->|"< 90 % bloqueos a tiempo"| V["Pivotar\nNotificación push a recepcionista\no confirmación activa semanal"]:::no
```

- **Supuesto a probar:** La Dra. S. definirá su disponibilidad al inicio y actualizará los bloqueos de agenda de forma consistente sin requerir intervención constante de la recepcionista.
- **Hipótesis:** Creemos que la Dra. S. registrará los bloqueos de agenda dentro de las 2 h de surgir un imprevisto si dispone de un flujo de bloqueo de 2 pasos o menos accesible desde su celular, porque `doctora.md` muestra que el acceso remoto a la agenda es su dolor principal y ya usa el celular para comunicarse con la clínica.
- **Señal medible:** Porcentaje de bloqueos de agenda registrados dentro de las 2 h de surgir el imprevisto, sobre el total de bloqueos necesarios en el piloto de 2 semanas.
- **Criterio de éxito:** ≥90 % de los bloqueos necesarios durante el piloto de 2 semanas se registran en la agenda digital dentro de las 2 h de conocido el imprevisto.
- **Experimento:** Piloto Mago de Oz de 2 semanas: entregar a la médico una agenda en Google Calendar compartida con la recepcionista; pedirle que bloquee sus próximos imprevistos reales mediante ese flujo. Medir el tiempo de reacción por cada bloqueo y la fricción percibida con una encuesta de 3 preguntas al final.
- **Caja de tiempo/costo:** 2 semanas · costo $0 (Google Calendar gratuito).
- **Regla de decisión:** Si pasa (≥90 % a tiempo) → confiar en el modelo de auto-gestión de la médico sin red de seguridad adicional. Si falla (<90 %) → agregar notificación push a la recepcionista como fallback, o requerir confirmación activa de disponibilidad semanal en lugar de esperar que la médico bloquee.

---

## Secuencia de aprendizaje recomendada

```mermaid
flowchart LR
  classDef alto fill:#F6E2DD,stroke:#B3402F,color:#0E1A26;
  classDef medio fill:#F6E3BC,stroke:#9A6605,color:#0E1A26;
  classDef ok fill:#E3F1E8,stroke:#2E7D52,color:#0E1A26;
  H1["H-01\nBroadcast WhatsApp\n1 semana"]:::alto
  H2["H-02\nMago de Oz recepcionista\n1 semana"]:::alto
  H3["H-03\nDesk research costo\n3 días"]:::medio
  H4["H-04\nPiloto médico\n2 semanas"]:::medio
  H1 & H2 & H3 --> |"Semana 1 — en paralelo"| D{Decisiones\nde canal\ny flujo}
  D --> H4
  H4 --> FIN["Listo para\nconstruir MVP"]:::ok
```

H-01, H-02 y H-03 corren en paralelo durante la primera semana (costo total $0). H-04 empieza en la semana siguiente y puede solapar con el inicio de construcción de lo ya validado.
