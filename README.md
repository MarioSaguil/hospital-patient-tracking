# 🏥 Hospital Patient Tracking System

> Sistema de control y seguimiento de pacientes en tiempo real para hospitales en Guatemala

[![Estado](https://img.shields.io/badge/Estado-En%20Desarrollo-yellow)](https://github.com/MarioSaguil/hospital-patient-tracking)
[![Licencia](https://img.shields.io/badge/Licencia-MIT-blue)](LICENSE)
[![Sector](https://img.shields.io/badge/Sector-Salud%20Digital-green)](https://github.com/MarioSaguil/hospital-patient-tracking)

---

## 📋 Descripción

En muchos hospitales de Guatemala, el historial clínico se gestiona en papel o archivos Excel desactualizados. Esto genera pérdida de información entre turnos, duplicación de registros y riesgos para la vida de los pacientes.

Este proyecto busca solucionar eso con una plataforma centralizada de gestión hospitalaria.

---

## 🎯 Funcionalidades Principales

### 1. Historial Clínico Centralizado
- Un único punto de verdad por paciente
- Sin duplicados ni pérdida de información entre turnos
- Acceso seguro desde cualquier área del hospital

### 2. Seguimiento en Tiempo Real
- Estado actualizado de cada paciente (área, médico asignado, alertas)
- Dashboard visual para administradores y personal médico
- Alertas activas por evolución de caso

### 3. Trazabilidad Total de Flujo
- Registro: Urgencias → Hospitalización → Laboratorio → Alta
- Timestamp y responsable en cada transición
- Auditoría completa de accesos y modificaciones

---

## 🔒 Seguridad y Privacidad

- Control de acceso por roles (médico, enfermero, administrador)
- Cifrado de datos en reposo y en tránsito
- Auditoría de cada acceso al expediente

---

## 🏗️ Arquitectura (En Diseño)

```
Frontend Web App
      |
   API REST
      |
 ┌────┴────────────────┐
 Auth & RBAC    Patient Records
                Tracking Module
                Audit Module
      |
  Base de Datos (Alta Disponibilidad)
```

**Principios de diseño:**
- Alta disponibilidad 24/7
- Funcionamiento offline con sincronización posterior
- Interfaz simple para personal médico

---

## 👨‍💻 Sobre el Desarrollador

**Mario René Sagüil Méndez**
Ingeniero en Sistemas | Especialista en Redes y Ciberseguridad
Técnico Especializado en Transmisión — Claro Guatemala (14+ años)

**Certificaciones:**
- Cybersecurity Professional LCSPC — CertiProf (2024)
- Perito Forense Informático — Redlif.org (2018)
- Windows Server, Active Directory, PowerShell — Udemy (2021)
- Recuperación Avanzada de Datos (PC-3000) — DataClinic México (2022)

---

## 🤝 Colaboración

Busco:
- Desarrolladores interesados en salud digital
- Profesionales del sector salud para feedback de flujos reales
- Instituciones hospitalarias interesadas en pilotar la solución

📧 mariorsaguilm@gmail.com
💼 https://www.linkedin.com/in/mario-rene-saguil

---

> *En salud, cada segundo cuenta. Construyamos infraestructura a la altura.*
