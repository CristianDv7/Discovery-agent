# Hipótesis y Experimentos — Ubicate

Ordenadas de mayor a menor riesgo: primero lo que más puede tumbar el MVP.

---

### [H-01] Búsqueda digital activa de negocios locales — riesgo: alto

- **Supuesto a probar:** Los consumidores buscan activamente negocios de barrio en el teléfono cuando tienen una necesidad inmediata, en lugar de depender solo de recomendaciones boca a boca o de lo que ven caminando.
- **Hipótesis:** Creemos que el consumidor de barrio buscará en el teléfono cuando necesite un servicio local (imprimir, comer, cortarse), si percibe que existe una forma sencilla de hacerlo, porque la incertidumbre de ir sin información previa es motivación suficiente para buscar digitalmente.
- **Señal medible:** Porcentaje de consumidores entrevistados que reportan haber buscado (o intentado buscar) online antes de su última visita no planificada a un negocio de barrio.
- **Criterio de éxito:** Al menos 60% de los 15 consumidores encuestados declaran haber buscado el negocio online antes de ir, en los últimos 30 días.
- **Experimento:** Entrevista dirigida — 15 consumidores de barrio, preguntas estructuradas sobre su último episodio de búsqueda de un negocio local no planificado. 20 min por sesión.
- **Caja de tiempo/costo:** 2 semanas · costo: 0.
- **Regla de decisión:** Si pasa → la demanda de búsqueda digital existe; continuar con H-02 y H-03 en paralelo. Si falla → el comportamiento dominante es boca a boca o visual; pivotar el canal hacia distribución push (QR en el local, enlace compartible) en lugar de búsqueda orgánica.

```mermaid
flowchart TD
  classDef test fill:#F6E2DD,stroke:#B3402F,color:#0E1A26;
  classDef ok fill:#E3F1E8,stroke:#2E7D52,color:#0E1A26;
  classDef no fill:#F6E2DD,stroke:#B3402F,color:#0E1A26;
  H["H-01: Entrevista a 15 consumidores\n¿buscó online antes de ir?"]:::test
  H -->|"≥60% declaran que sí"| K["Confirmar demanda digital\n→ continuar H-02 + H-03"]:::ok
  H -->|"<60%"| V["Pivotar a canal push\n(QR, enlace compartido)\nReplantear descubrimiento"]:::no
```

---

### [H-02] Mantenimiento del perfil por el comerciante — riesgo: alto

- **Supuesto a probar:** El comerciante actualiza su perfil en Ubicate al menos dos veces al mes sin recordatorios externos, motivado por el ahorro de tiempo en respuestas repetitivas por WhatsApp.
- **Hipótesis:** Creemos que el comerciante local actualizará su perfil al menos 2 veces al mes si el proceso toma menos de 2 minutos, porque el dolor de atender preguntas repetitivas por WhatsApp (horario, precios, servicios) es motivación suficiente para mantener la información vigente sin intervención externa.
- **Señal medible:** Número de actualizaciones de perfil realizadas por comerciante durante los primeros 30 días desde el registro, sin recordatorio del equipo de Ubicate.
- **Criterio de éxito:** Al menos 60% de los 10 comerciantes del piloto realizan 2 o más actualizaciones de contenido en sus primeros 30 días sin recordatorio externo.
- **Experimento:** Mago de Oz — registrar 10 locales manualmente en una página Notion o Google Sites pública, entregar acceso de edición a cada comerciante y observar su actividad durante 30 días sin intervención.
- **Caja de tiempo/costo:** 30 días · costo: 0.
- **Regla de decisión:** Si pasa → el comerciante tiene motivación intrínseca; el MVP puede asumir actualización orgánica sin recordatorios. Si falla → la plataforma necesita recordatorios proactivos o una propuesta de valor más tangible para el comerciante (mostrar cuántas personas vieron el perfil) antes de escalar.

```mermaid
flowchart TD
  classDef test fill:#F6E2DD,stroke:#B3402F,color:#0E1A26;
  classDef ok fill:#E3F1E8,stroke:#2E7D52,color:#0E1A26;
  classDef no fill:#F6E2DD,stroke:#B3402F,color:#0E1A26;
  H["H-02: Mago de Oz — 10 locales en Notion\n30 días sin recordatorios"]:::test
  H -->|"≥60% hacen 2+ actualizaciones"| K["Actualización orgánica viable\n→ no se requieren recordatorios en MVP"]:::ok
  H -->|"<60%"| V["Añadir recordatorio proactivo\n+ métrica de visitas para el comerciante\nAntes de escalar"]:::no
```

---

### [H-03] Suficiencia del perfil para cerrar la decisión del consumidor — riesgo: alto

- **Supuesto a probar:** Un consumidor que llega al perfil de un local en Ubicate (horario, servicios, fotos y botón WhatsApp) toma acción concreta — va al local o escribe por WhatsApp — sin buscar información adicional en otro canal.
- **Hipótesis:** Creemos que el consumidor que ve un perfil completo (horario actualizado, servicios, al menos una foto y botón WhatsApp) contactará o visitará el local sin buscar más, porque reducir la incertidumbre de si está abierto y si ofrece lo que necesita es suficiente para cerrar la decisión.
- **Señal medible:** Porcentaje de participantes del test de concepto que declaran que con la información del perfil mostrado tomarían acción (ir o escribir) sin consultar ninguna otra fuente.
- **Criterio de éxito:** Al menos 50% de los 10 participantes del test de concepto declaran que irían o escribirían al local solo con la información del perfil, sin buscar más.
- **Experimento:** Test de concepto — mostrar a 10 consumidores un perfil mockup (Figma o página estática) de un negocio local real y preguntarles si con esa información actuarían o qué les falta para decidir.
- **Caja de tiempo/costo:** 1 semana · costo: 0.
- **Regla de decisión:** Si pasa → el perfil mínimo definido es suficiente; construir el MVP con ese conjunto de campos. Si falla → identificar qué información concreta falta para decidir (ej. precio exacto, disponibilidad) e incorporarla al perfil antes de construir.

```mermaid
flowchart TD
  classDef test fill:#F6E2DD,stroke:#B3402F,color:#0E1A26;
  classDef ok fill:#E3F1E8,stroke:#2E7D52,color:#0E1A26;
  classDef no fill:#F6E2DD,stroke:#B3402F,color:#0E1A26;
  H["H-03: Test de concepto — 10 consumidores\n¿actuarías con este perfil?"]:::test
  H -->|"≥50% irían o escribirían"| K["Perfil mínimo suficiente\n→ construir MVP con estos campos"]:::ok
  H -->|"<50%"| V["Identificar qué falta\n(precio, disponibilidad…)\nAgregar al perfil antes de construir"]:::no
```

---

### [H-04] Conversión del perfil a contacto por WhatsApp — riesgo: medio

- **Supuesto a probar:** El consumidor que llega al perfil de un local en Ubicate usará el botón de WhatsApp para contactar, en lugar de llamar, ir sin avisar o abandonar la búsqueda.
- **Hipótesis:** Creemos que al menos 4 de cada 10 consumidores que consulten el perfil de un local tocarán el botón de WhatsApp para contactar, porque WhatsApp ya es el canal de comunicación preferido con negocios locales y eliminar la fricción de buscar el número es suficiente para cerrar la brecha del primer contacto.
- **Señal medible:** Tasa de clic en el botón de WhatsApp por sesión de vista de perfil en el smoke test (clics en botón WhatsApp dividido por sesiones totales).
- **Criterio de éxito:** Al menos 40% de las sesiones de vista del perfil en el smoke test resultan en un clic al botón de WhatsApp, medido durante los primeros 14 días de distribución.
- **Experimento:** Smoke test — crear una página estática de un negocio local real (con su permiso) con el botón de WhatsApp integrado. Distribuir el enlace en 2-3 grupos de WhatsApp del barrio y medir clics vs visitas con un acortador de URL con analytics.
- **Caja de tiempo/costo:** 14 días · costo: 0.
- **Regla de decisión:** Si pasa → el botón WhatsApp es suficiente como llamada a la acción principal; mantenerlo como mecanismo central de contacto en el MVP. Si falla → investigar si el consumidor prefiere ir directamente o llamar; añadir opciones alternativas de contacto (mapa con ruta, botón de llamada) y reevaluar la jerarquía del perfil.

```mermaid
flowchart TD
  classDef test fill:#FFF8E6,stroke:#9A6605,color:#0E1A26;
  classDef ok fill:#E3F1E8,stroke:#2E7D52,color:#0E1A26;
  classDef no fill:#F6E2DD,stroke:#B3402F,color:#0E1A26;
  H["H-04: Smoke test — perfil estático\n14 días en grupos de barrio"]:::test
  H -->|"≥40% clics en botón WA"| K["WhatsApp es CTA suficiente\n→ mantener como contacto principal"]:::ok
  H -->|"<40%"| V["Añadir: mapa con ruta + botón llamar\nReevaluar jerarquía del perfil"]:::no
```
