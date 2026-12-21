# NóminaVE 2026 — Sistema Empresarial de Nómina y Gestión de Personal

Aplicación web empresarial de gestión de nómina, pasivos laborales y obligaciones parafiscales adaptada a la **normativa laboral y tributaria venezolana vigente en 2026**, diseñada bajo el sistema de diseño **SAP Fiori Horizon** (Morning & Evening Horizon).

> **[Ver Demo Interactiva en Vivo]([https://TU-ENLACE-DE-VERCEL.vercel.app](https://nominave-2026.vercel.app/))**  
> *(Incluye datos de prueba precargados y sincronización en vivo con la tasa oficial del BCV).*

---

## Capturas de Pantalla

| Modo Claro (Morning Horizon) | Modo Oscuro (Evening Horizon) |
| :---: | :---: |
| *<img width="1277" height="929" alt="Captura de pantalla 2026-12-20 230648" src="https://github.com/user-attachments/assets/0b27d9d2-92e5-430c-92a1-4e99f8c76ee9" />* | *<img width="1263" height="921" alt="Captura de pantalla 2026-12-20 230710" src="https://github.com/user-attachments/assets/0c82cae3-4a39-4e1e-abc9-cac2666cdad1" />* |

### Recibo de Pago / Finiquito (Formato PDF)
| *<img width="638" height="838" alt="Captura de pantalla 2026-12-20 230745" src="https://github.com/user-attachments/assets/fc78e8a7-bcc7-478a-adbf-ae38ab8733d6" />* |
---




## Capacidades Principales

* **Motor Legal Venezuela 2026 (9/9 pruebas unitarias):**
  * **IVSS y RPE:** Cálculo exacto según cantidad real de lunes del período (4 o 5 lunes) con topes diferenciados (5 SM para IVSS, 10 SM para RPE).
  * **LPPSS 9% (Forma 19 SENIAT):** Evaluación individual del piso del Ingreso Mínimo Integral Indexado (`MAX(TotalPagadoBs, IMII_Bs)`) antes de totalizar la base patronal.
  * **FAOV (BANAVIH) e ISLR:** Cálculo sobre salario integral y retención configurable según planilla AR-I.
  * **LOTTT:** Horas extras diurnas (+50%), bono nocturno (+30%), feriados, vacaciones, utilidades (retención INCES 0,5%) y **Liquidaciones de Egreso** (comparativa Garantía vs. Retroactivo Art. 142 + Indemnización Art. 92).
* **Multimoneda e Inmutabilidad:** Sincronización en vivo con la **Tasa Oficial del BCV** y congelamiento histórico de tasas y montos al cerrar nóminas o emitir finiquitos.
* **Operación Completa:** 7 módulos integrados (Launchpad Ejecutivo, Expedientes, Asistencia/Novedades, Préstamos por cuotas en Bs. o USD/BCV, Pre-Nómina/Cierre, Liquidaciones y Obligaciones Fiscales).
* **Exportables y Respaldo:** Generación de recibos de pago y finiquitos listos para PDF, archivos TXT bancarios, CSV de FAOV/Forma 19 y respaldo/restauración en JSON.

---

## Stack Tecnológico

* **Frontend:** React, TypeScript, Tailwind CSS, Lucide Icons
* **Diseño UI/UX:** SAP Fiori Horizon (Tema Claro / Oscuro)
* **Build & Testing:** Vite, pruebas unitarias automatizadas del motor legal
* **Despliegue:** Vercel

---

## Licencia y Código Fuente

Este repositorio funciona exclusivamente como **vitrina de demostración y documentación**. El código fuente completo se mantiene en un repositorio privado bajo derechos reservados.  
Para consultas comerciales, demos personalizadas o integración con backend (**FastAPI + PostgreSQL**), contáctame a través de mi perfil.
