# 🧠 BizAgent — Resumen Definitivo del Producto

## 1. Concepto central

BizAgent es un **agente de IA operativo para negocios locales** que actúa como recepcionista digital, filtro de leads y gestor de reputación.

Su objetivo no es ser un chatbot, sino un **sistema de trabajo autónomo progresivo**, inspirado en agentes tipo Claude Code:

> Un “empleado digital” que aprende del negocio, sugiere acciones y eventualmente actúa de forma autónoma sobre los canales del cliente.

El sistema permite dos modos de operación:

* **Modo asistido (por defecto):** la IA sugiere respuestas y el negocio aprueba con un clic
* **Modo autónomo (progresivo):** la IA responde automáticamente cuando el usuario confía en el sistema

Esto reduce fricción inicial y aumenta confianza (crítico para PYMES).

---

## 2. Arquitectura del producto (visión funcional)

El sistema se construye como un **AI Operator multi-canal**, pero con una jerarquía clara:

### 🧩 Núcleo del sistema

* Contexto del negocio (precios, horarios, servicios, tono)
* Memoria de clientes y conversaciones
* Skills (acciones ejecutables)
* Hooks (eventos automáticos)
* Motor de decisión IA

---

### 🧠 Capacidades del agente

El agente puede:

* Responder clientes en lenguaje natural
* Sugerir respuestas antes de enviarlas
* Aprender del historial del negocio
* Detectar intención de compra
* Filtrar leads calientes vs fríos
* Gestionar reservas
* Solicitar reseñas automáticamente
* Escalar conversaciones a humano
* Resumir actividad diaria del negocio

---

## 3. Sistema de interacción (clave del producto)

El comportamiento del agente evoluciona en 3 niveles:

### 🔵 Nivel 1 — Asistido (default)

* La IA responde → el usuario aprueba con un clic
* Permite control total
* Ideal para onboarding

---

### 🟡 Nivel 2 — Semi-autónomo

* Respuestas simples automáticas
* Casos complejos requieren aprobación
* Aprende patrones del negocio

---

### 🔴 Nivel 3 — Autónomo

* Respuestas automáticas completas
* Solo escalamientos importantes
* Operación 24/7 sin intervención humana

---

## 4. Modos de despliegue (orden actualizado)

---

### 🟢 1. Micro-página tipo Linktree (CORE MVP)

El negocio recibe una página como:

> negocio.bizagent.io

Incluye:

* información básica del negocio
* enlaces (Instagram, WhatsApp, reservas, etc.)
* chatbot IA integrado
* formulario de contacto inteligente

💡 Esto es el producto base.

---

### 🟣 2. Chat web embebido (v2.1)

* widget JS para insertar en webs existentes
* burbuja de chat IA
* sincronizado con el mismo agente

👉 usado cuando el negocio ya tiene web

---

### 🟠 3. WhatsApp add-on (v2.2 premium)

* integración con WhatsApp Business API
* mismo agente, mismo contexto
* canal de alta conversión

💰 Es un módulo premium, NO el core

---

## 5. Reputation Booster (núcleo de crecimiento)

Sistema automático que:

* detecta conversaciones positivas
* identifica clientes satisfechos
* solicita reseñas en Google Maps automáticamente
* redirige feedback negativo al propietario
* mejora SEO local indirectamente

👉 Este módulo es clave porque:

* genera crecimiento orgánico
* impacta ingresos reales del negocio
* aumenta retención del SaaS

