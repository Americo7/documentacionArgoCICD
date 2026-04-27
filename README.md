# 📘 Documentación Técnica – CI/CD con Argo Workflows y Argo CD (Junio 2025)

Este repositorio contiene la documentación técnica y evidencias generadas durante el desarrollo e implementación de un flujo GitOps completo con herramientas como **Argo CD**, **Argo Workflows**, **Helm**, **Kaniko**, y **Sealed Secrets**, en un entorno Kubernetes on-premises.

Está organizado en secciones temáticas y enriquecido con capturas que evidencian cada etapa del pipeline CI/CD.

---

## 🗂️ Índice de Documentos

| Sección                              | Archivo                            |
|--------------------------------------|-------------------------------------|
| 📦 Despliegue con Argo CD            | [argo_cd.md](argo_cd.md)           |
| 🚀 Automatización con Argo Workflows | [argo_workflows.md](argo_workflows.md) |
| 🔁 Eventos y triggers con Argo Events| [argo_events.md](argo_events.md)   |
| 🔄 Flujo completo CI/CD              | [flujo_completo.md](flujo_completo.md) |
| 🔐 Gestión de secretos               | [sealed_secret](sealed_secret)     |
| 💾 Volúmenes y almacenamiento        | [volumenes.md](volumenes.md)       |

---

## 🖼️ Evidencias gráficas

Las capturas utilizadas en los documentos anteriores se encuentran organizadas en la carpeta:

```
Images/
├── image-1.png
├── image-2.png
├── ...
```

Estas imágenes son referenciadas desde los `.md` para contextualizar cada proceso.

---

## 🎯 Objetivo del Proyecto

Diseñar e implementar una arquitectura GitOps integral para entornos Kubernetes on-premises, que permita gestionar de forma automatizada, segura y controlada el ciclo completo de integración y despliegue continuo (CI/CD) de múltiples aplicaciones internas.

El proyecto hace uso de un ecosistema basado en **Argo Workflows**, **Argo CD**, **Helm**, **Kaniko** y **Sealed Secrets**, permitiendo:

- 🔁 Automatizar pipelines de build y push de imágenes Docker con Kaniko
- 🔧 Gestionar múltiples entornos (`preprod`, `prod`) mediante charts Helm personalizados
- 🔐 Manejar variables y credenciales con SealedSecrets de forma segura y declarativa
- 🛡️ Usar claves SSH dedicadas para sincronización segura vía Git
- ⚙️ Separar lógicamente los componentes (backend, frontend, correspondencia) en subproyectos Helm independientes
- 📦 Realizar despliegues declarativos y auditables mediante Argo CD
- 📚 Documentar el flujo técnico completo como respaldo para auditoría o formación de equipos


---
