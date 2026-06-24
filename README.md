# Portafolio Full-Stack & Inteligencia Artificial

**Desarrollador de software · Ciencia de datos · Integración de modelos fundacionales**

Portafolio técnico orientado a evidenciar experiencia en **despliegue en producción**, **flujos end-to-end de datos**, **neuroevolución aplicada** y **consumo de modelos fundacionales** (LLMs) en entornos empresariales reales.

> Documentación de proyectos desarrollados — sin código fuente en este repositorio. Los casos de éxito incluyen enlaces a producción y referencias técnicas verificables.

---

## Sobre mí

Ingeniero en electronica y estudiante de maestria en ciencia de datos en CENIDET con trayectoria en el desarrollo de soluciones web en producción, sistemas de clasificación basados en **programación genética (GA)** y plataformas omnicanal con **chatbots de ventas** respaldados por LLMs. Mi enfoque combina ingeniería de software rigurosa, **data wrangling** sobre estructuras JSON/SQL y **prompt engineering** para mantener respuestas deterministas en contextos de negocio.

**Convocatoria:** Programa de Formación en IA (CPFIA)

---

## Mapa de competencias

| Área | Tecnologías y prácticas |
|------|-------------------------|
| **Frontend** | HTML5, CSS3 responsivo, JavaScript (vanilla), React 19, Next.js 16, Tailwind CSS 4 |
| **Backend** | Node.js / Express, TypeScript, Prisma ORM, PostgreSQL 16 |
| **Ciencia de datos** | Python, NumPy, SciPy, scikit-learn, DEAP, validación cruzada estratificada |
| **IA / LLMs** | OpenAI Chat Completions, Anthropic Claude, Ollama (prototipos), arquitectura híbrida reglas + IA |
| **APIs e integraciones** | WhatsApp Cloud API, Meta Graph, Mercado Pago, PayPal, Google Calendar / Gmail / Drive / Places, TikTok Content API, X (Twitter) API v2 |
| **Infraestructura** | VPS Ubuntu (Hostinger), Nginx, systemd, Docker, SSL (Let's Encrypt), despliegue estático + API |

---

## Proyectos en producción y desarrollo

### Estado general

| Proyecto | Estado | Rol |
|----------|--------|-----|
| **TIISA — Plataforma corporativa** | ✅ En producción | Full-Stack + despliegue |
| **Clasificador neuroevolutivo (GA)** | ✅ Finalizado | ML / neuroevolución |
| **CRM + Chatbot de ventas** | 🚧 En desarrollo | Full-Stack AI + integraciones |

---

## 1. TIISA Platform — Interfaz de Despliegue Full-Stack con Arquitectura Data-Driven

### Título técnico
**TIISA Platform** — Plataforma corporativa data-driven para despliegue de contenido estructurado en producción.

### Descripción general

Sitio web corporativo para **TIISA Construcciones Metálicas S.A. de C.V.**, empresa del sector industrial en CDMX especializada en cubiertas, fachadas, estructuras metálicas, domos, obra civil, limpieza de obras y pintura industrial.

**Problema de negocio:** La empresa necesitaba una presencia digital profesional que mostrara su portafolio de obra (250+ fotografías), catálogo de servicios, clientes corporativos (Walmart, Sam's Club, entre otros) y canales de contacto — sin depender de un CMS propietario costoso ni de un equipo técnico para cada actualización de contenido.

**Tipo de empresa objetivo:** PyMEs y empresas industriales B2B que requieren sitios de alto impacto visual, contenido editable y despliegue confiable en infraestructura propia.

**Enlace en producción:** [https://tiisa.mx](https://tiisa.mx)

### Pipeline de datos e integración (flujo end-to-end)

```
assets/ (imágenes por servicio)
        │
        ▼
scripts/sync_data_from_assets.py   ← Data wrangling: escaneo, normalización, captions
        │
        ▼
data/data.json                     ← Fuente única de verdad (~2 400 líneas estructuradas)
        │
        ├─► Modo estático: fetch('data/data.json')
        │
        └─► Modo API: GET /api/data  (Express + Helmet + CORS)
                │
                ▼
        js/main.js → renderAbout | renderServices | renderGallery | renderContacts
                │
                ▼
        Navegador (Lightbox, filtros de galería, WhatsApp deep link, video modal)
```

El frontend implementa un **patrón de consumo dual**: carga directa del JSON estático o consumo vía API REST según `window.TIISA_API_BASE`, lo que permite **optimización de latencia** en producción (archivos estáticos en CDN/Nginx) o centralización del contenido detrás de un reverse proxy.

### Arquitectura de datos y backend (vínculo con ciencia de datos)

| Componente | Función |
|------------|---------|
| `data/data.json` | CMS estructurado: about, misión, visión, 7+ catálogos de servicio, galería con categorías, clientes, contactos, WhatsApp |
| `sync_data_from_assets.py` | **Data wrangling automatizado**: recorre `assets/<carpeta>`, genera `photos[]` y `gallery[]` con títulos/captions rotativos profesionales |
| `backend/src/routes/data.js` | Sirve el JSON validado vía `GET /api/data` |
| `backend/src/routes/contact.js` | `POST /api/contact` con validación **Zod**, persistencia append-only en `contacts.jsonl`, notificación SMTP opcional |
| `backend/src/server.js` | Express con Helmet, CORS configurable, rate limiting, healthcheck `/health` |

**Conceptos aplicados:** separación contenido/presentación, pipeline ETL ligero (assets → JSON), validación de esquemas en entrada de API, despliegue sin fuga de datos sensibles en el frontend.

### Estrategia de calidad y consistencia de contenido

Aunque TIISA no consume LLMs, aplica principios análogos a la **mitigación de inconsistencias**:

- **Fuente única de verdad** en `data.json` — sin textos hardcodeados dispersos en HTML.
- **Escape HTML** sistemático en renderizado (`escapeHtml`) para prevenir inyección XSS.
- **Script de sincronización determinista** — las fotos en disco son la verdad; el JSON se regenera, no se edita manualmente foto por foto.
- **Validación Zod** en el endpoint de contacto — rechazo de payloads malformados antes de persistencia.

### Stack tecnológico y despliegue

| Capa | Tecnología |
|------|------------|
| Frontend | HTML5 semántico, CSS3 (design system responsivo), JavaScript ES6+ modular |
| Contenido | JSON-driven CMS |
| Backend opcional | Node.js 18+, Express 4 (ESM), Zod, Nodemailer |
| Tooling | Python 3 (sync script), Apache `.htaccess` |
| Producción | **Hostinger VPS** — Ubuntu 24.04, Nginx, SSL, systemd (`tiisa-api`), ruta `/var/www/tiisa/` |

**Infraestructura optimizada para Hostinger:** sitio estático servido por Nginx con caché de assets; API Node detrás de reverse proxy en `/api/*`; `data.json` en `/var/www/tiisa/data/data.json` (ruta crítica de despliegue).

### Capturas y evidencia

<!-- Reemplazar con imágenes reales -->
| Vista | Enlace |
|-------|--------|
| Sitio en producción | [tiisa.mx](https://tiisa.mx) |
| Galería de obra | `https://tiisa.mx/#galeria` |
| Catálogo de servicios | `https://tiisa.mx/#servicios` |

---

## 2. Clasificador Neuroevolutivo con Programación Genética — Red Neuronal Funcional

### Título técnico
**Functional MLP + Genetic Algorithm Classifier** — Clasificador interpretable por neuroevolución sin backpropagation.

### Descripción general

Sistema de clasificación supervisada que evoluciona una **red neuronal funcional** mediante algoritmos genéticos (biblioteca **DEAP**). A diferencia de un MLP clásico entrenado por gradiente, las conexiones son **funciones paramétricas no lineales** (bibliotecas W1/W2) combinadas con activaciones por neurona, codificadas en un cromosoma real evolucionado por selección, cruce y mutación gaussiana.

**Problema de negocio / investigación:** Obtener modelos de clasificación con **ecuaciones interpretables** exportables a LaTeX, comparables contra baselines de scikit-learn (regresión logística, Dummy estratificado), con protocolo de evaluación riguroso que evite sobreajuste del fitness evolutivo.

**Datasets evaluados:** Iris, Wine (white), WDBC (breast cancer).

**Estado:** ✅ Finalizado — incluye documentación técnica, informe, presentación y artículo académico (IFAC/CITCA, TecNM/Cenidet).

### Pipeline de inteligencia artificial (flujo end-to-end)

```
Dataset (CSV) ──► Carga y estratificación
                      │
                      ▼
        Holdout repetido (30× 80/20) + Repeated Stratified K-Fold (10×3)
                      │
                      ▼
        Split interno: fit / val / test
        (fitness del GA = accuracy en val − penalización de complejidad)
                      │
                      ▼
        Estandarización μ,σ solo desde fit (sin fuga de val/test)
                      │
                      ▼
        DEAP: población → evaluación → selección → cruce por neurona → mutación
                      │
                      ▼
        FunctionalMLP.decode(genoma) → forward_batch → softmax
                      │
                      ▼
        Métricas: accuracy, F1 macro, log-loss, matrices de confusión
        Export: ecuaciones_funcionales.tex, funciones_seleccionadas.py, CSVs
```

### Estrategia de mitigación de sobreajuste (análogo a alucinaciones en ML)

| Técnica | Propósito |
|---------|-----------|
| Fitness en **validación interna**, no en train | Evita que el GA optimice ruido del subconjunto fit |
| Penalización de complejidad (`ALPHA_LAYERS`, `BETA_NEURONS`) | Occam's razor evolutivo — preferir arquitecturas más simples |
| `STANDARDIZE_USE_FULL_TRAIN_FOR_mu_sigma = False` | μ/σ calculados solo en fit; val y test no contaminan escalado |
| Repeated stratified K-fold + holdout repetido | Estimación robusta de generalización |
| Baselines sklearn en mismas particiones | Comparación honesta vs métodos clásicos |
| Estabilidad numérica (`EPS`, `CLIP_EXP`, `THR_*`) | Inferencia determinista sin overflow en softmax |

### Arquitectura de datos

- **Entrada:** matrices `X` (features) e `y` (etiquetas) desde CSV con loaders por dataset.
- **Cromosoma:** genes de arquitectura (capas, neuronas, fan-in) + genes de función (W1/W2) + activaciones (ACT_FUNCS) + parámetros continuos.
- **Salida:** ecuaciones simbólicas por neurona, histogramas de arquitecturas, curvas de fitness por generación, confusion matrices por fold.

### Resultados reportados (Iris)

| Métrica | Valor |
|---------|-------|
| Accuracy media | **0.8927** |
| F1 macro | **0.8912** |
| Protocolo | Holdout estratificado repetido + K-fold |

### Stack tecnológico

Python 3 · NumPy · SciPy · Matplotlib · DEAP · scikit-learn · Jupyter/Colab · LaTeX (export de ecuaciones)

### Enlaces y evidencia

<!-- Reemplazar con URLs reales de paper, Colab o demo -->
| Recurso | Enlace |
|---------|--------|
| Artículo académico (IFAC/CITCA) | `[PENDIENTE: enlace DOI o repositorio institucional]` |
| Notebook Colab | `[PENDIENTE: enlace Colab]` |
| Informe técnico | `[PENDIENTE: enlace PDF]` |

---

## 3. CRM + Chatbot de Ventas Omnicanal — Full-Stack AI (En desarrollo)

### Título técnico
**Florist CRM + Hybrid Sales Bot** — Plataforma omnicanal con consumo de modelos fundacionales y arquitectura híbrida reglas + LLM.

### Descripción general

CRM web completo para operación de florería: inventario en tiempo real, pipeline de ventas, contactos, tareas, cierre de día, pagos (Mercado Pago, PayPal, SPEI), calendario con Google Calendar y **chatbot de ventas** en WhatsApp y widget web embebible.

**Problema de negocio:** Centralizar la operación de una PyME (ventas, stock, mensajería, pagos) en un solo sistema — tipo GoHighLevel a medida — con un bot que conozca precios y disponibilidad reales sin inventar información.

**Estado:** 🚧 En desarrollo activo — Fases 1–3 completadas (fundación, mensajería/pagos, calendario/seguridad); Fase 4 (marketing/redes) en progreso.

### Pipeline de inteligencia artificial e integración de LLMs

```
Usuario (WhatsApp / Widget web)
        │
        ▼
/api/webhooks/whatsapp  |  /api/chat/web
        │
        ▼
lib/bot/router.ts ──► ¿Mensaje estructurado (menú/pedido)?
        │                    │
        │ Sí                 │ No (texto libre)
        ▼                    ▼
lib/bot/engine.ts      lib/bot/ai.ts
(máquina de estados)   (OpenAI / Claude)
        │                    │
        │                    ├─► buildSystemPrompt(knowledge)
        │                    │   (catálogo + horarios desde PostgreSQL)
        │                    │
        │                    ├─► temperature: 0.4, max_tokens: 600
        │                    │
        │                    └─► Respuesta JSON: { message, action }
        │
        ▼
PostgreSQL (Prisma) — productos, pedidos, conversaciones, pagos, auditoría
        │
        ▼
Handoff a vendedora humana → link Mercado Pago / datos SPEI
```

**Consumo de modelos fundacionales:**

| Proveedor | Endpoint | Uso |
|-----------|----------|-----|
| **OpenAI** | `POST /v1/chat/completions` | Texto libre del cliente, parsing de intención |
| **Anthropic Claude** | `POST /v1/messages` | Fallback / proveedor alternativo configurable |
| **Fallback local** | Reglas deterministas | Operación sin API key (modo degradado) |

### Estrategia de mitigación de alucinaciones y prompt engineering

El system prompt se construye dinámicamente desde la base de datos (`buildBotKnowledge` + `buildSystemPrompt`):

1. **Grounding en datos reales:** catálogo, precios, stock, horarios y zonas de entrega inyectados en cada llamada — la lista de productos es la **única fuente de verdad**.
2. **Reglas estrictas en prompt:** prohibición explícita de inventar productos, precios o links de pago.
3. **Temperatura baja (`0.4`):** respuestas más deterministas y alineadas al contexto de negocio.
4. **Salida estructurada JSON:** `{"message":"...", "action":"NONE|START_ORDER|SHOW_CATALOG|SHOW_HOURS|HANDOFF"}` — parseada y validada contra enum permitido.
5. **Arquitectura híbrida:** el flujo de pedido (producto → cantidad → dirección → dedicatoria → pago) corre en **máquina de estados determinista**; el LLM solo interviene en texto libre fuera del menú.
6. **Handoff automático:** clientes molestos o consultas fuera de alcance → acción `HANDOFF` a vendedora humana.
7. **Límite de tokens (`max_tokens: 600`)** y truncado de mensaje (`slice(0, 2000)`) para **optimización de latencia** y costo.

### Arquitectura de datos y backend

| Módulo | Tecnología |
|--------|------------|
| ORM / DB | Prisma 6 + PostgreSQL 16 (Docker) |
| Auth | JWT (jose) + bcrypt, roles Admin/Vendedora |
| Tokens OAuth | Cifrado AES-256-GCM en BD (Google Calendar) |
| Auditoría | `AuditLog` — login, CRUD, cambios de configuración |
| Colas (planificado) | Redis en `docker-compose.yml` |

**Data wrangling en tiempo real:** cada mensaje del bot dispara consultas paralelas (`Promise.all`) a `businessSettings`, `product` (filtro online + stock > 0), estado de tienda y horarios — el prompt se reconstruye con datos frescos, no con caché estático.

### Integraciones API (ecosistema completo)

| API / Servicio | Función en el sistema |
|----------------|----------------------|
| **Meta WhatsApp Cloud API** | Webhook bidireccional, verificación, envío de mensajes |
| **OpenAI Chat Completions** | Comprensión de texto libre del cliente |
| **Anthropic Messages API** | Proveedor LLM alternativo |
| **Mercado Pago** | Links de pago + webhook de confirmación |
| **PayPal** | Checkout + webhook |
| **Google Calendar API** | OAuth 2.0, sync de eventos |
| **Gmail / Google Drive / Contacts** | Integraciones planificadas (Fase 4) |
| **Meta Graph API** | Publicación Instagram/Facebook |
| **TikTok Content Posting API** | OAuth + publicación |
| **X (Twitter) API v2** | Publicación social |
| **Google Places API** | Reseñas y reputación |

### Stack tecnológico y despliegue

Next.js 16 (App Router) · TypeScript · React 19 · Tailwind CSS 4 · Prisma · PostgreSQL · Docker Compose · planificado en VPS (Railway / Render / Hostinger)

### Enlaces y evidencia

<!-- Reemplazar cuando esté en producción -->
| Recurso | Enlace |
|---------|--------|
| Demo local (widget) | `http://localhost:3000/widget` |
| Producción | `[PENDIENTE: dominio de producción]` |
| Demo en video | `[PENDIENTE: enlace Loom/YouTube]` |

---

## Visión integrada: de datos a despliegue en producción

```mermaid
flowchart LR
    subgraph Datos
        A[Assets / CSV / PostgreSQL]
    end
    subgraph Procesamiento
        B[Python ETL / Prisma ORM / Prompt Builder]
    end
    subgraph Modelos
        C[GA Functional MLP]
        D[OpenAI / Claude]
    end
    subgraph Despliegue
        E[Hostinger VPS / Nginx]
        F[Next.js + Docker]
    end
    A --> B
    B --> C
    B --> D
    C --> G[Clasificación interpretable]
    D --> H[Chatbot de ventas]
    B --> E
    B --> F
    E --> I[tiisa.mx]
    F --> J[CRM en producción]
```

---

## Cómo usar este repositorio

Este repositorio es un **portafolio documental** para convocatorias técnicas (CPFIA y procesos de reclutamiento). Contiene:

- Descripción arquitectónica de cada proyecto
- Flujos end-to-end documentados
- Tablas de stack, APIs e integraciones
- Placeholders para enlaces de producción y evidencia

**No incluye código fuente** de los proyectos por acuerdos de cliente y propiedad intelectual. El código y los despliegues son verificables bajo solicitud en entrevista técnica.

---

## Contacto

<!-- Personalizar -->
| Canal | Detalle |
|-------|---------|
| GitHub | `antonio1818` |
| LinkedIn | `Pendiente` |
| Correo | `aguilarpatricioantonio@gmail.com` |
| Web | [tiisa.mx](https://tiisa.mx) |

---

*Última actualización: junio 2026*
