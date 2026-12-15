# Infraestructura como Código I (AUY1103) — Evaluación Final Transversal

Wiki del proyecto Terraform que despliega una plataforma web de tres capas en **AWS Academy Learner Lab**, gobernada por **cuatro ambientes** (`dev`, `qa`, `staging`, `prod`) desde una única base de código.

| | |
| :--- | :--- |
| **Responsable** | Albert Ruiz |
| **Asignatura** | AUY1103 — Infraestructura como Código I (Duoc UC) |
| **Evaluación** | Evaluación Final Transversal, ejecución práctica (40%) |
| **Tecnologías** | Terraform ≥ 1.10 · AWS provider 6.x · AWS CLI v2 · PowerShell |
| **Estado** | ✅ Ciclo de vida completo en `dev` (15-12-2026): desplegado (44 recursos), verificado (`plan` sin cambios y 35 recursos en AWS con `GestionadoPor=Terraform`) y destruido (`44 destroyed`). Ver [Evidencias](10-Evidencias) |

![Portal web desplegado](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/08a_portal_web_alb.png)

## Qué hace

- **Red:** VPC por ambiente con subredes públicas y de datos, construida con el módulo oficial `terraform-aws-modules/vpc/aws`.
- **Cómputo:** una EC2 con el portal web y entre 1 y 4 EC2 backend, creadas con un módulo local reutilizable.
- **Balanceo:** dos Application Load Balancers, uno para el portal y otro para la API.
- **Datos:** RDS MySQL 8.0 con backups, snapshot final y protección de borrado en prod.
- **Objetos nuevos:** credenciales de la BD en Secrets Manager, manifiesto del despliegue en SSM Parameter Store y alarma de CloudWatch con SNS.
- **Estado remoto:** bucket S3 versionado, cifrado y con bloqueo de estado (`use_lockfile`).
- **Automatización:** scripts PowerShell que ejecutan el ciclo de vida completo y guardan evidencia de cada paso.

## Navegación

| Página | Contenido |
| :--- | :--- |
| [Arquitectura](01-Arquitectura) | Diagrama, componentes y estructura del repositorio |
| [Requisitos y credenciales](02-Requisitos-y-credenciales) | Herramientas y cómo cargar las credenciales del lab |
| [Guía de despliegue](03-Guia-de-despliegue) | Scripts, comandos equivalentes y guion de la evaluación |
| [Ambientes y variables](04-Ambientes-y-variables) | Ítem II: tamaños, regiones, políticas de seguridad y 4 ambientes |
| [Backend y estado remoto](05-Backend-y-estado-remoto) | Bucket S3, workspaces y bloqueo de estado |
| [Detección de drift](06-Deteccion-de-drift) | Cómo se detectan y corrigen las discrepancias |
| [Objetos nuevos](07-Objetos-nuevos) | Ítem I paso 5: Secrets Manager, SSM y CloudWatch |
| [Límites del Learner Lab](08-Limites-del-Learner-Lab) | Restricciones del laboratorio y cómo se respetan |
| [Resolución de problemas](09-Resolucion-de-problemas) | Incidencias reales y sus soluciones |
| [Evidencias](10-Evidencias) | Capturas en alta resolución del despliegue |

## Inicio rápido

```powershell
git clone https://github.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz.git
cd Infra_cod_I_Eva_Tranv_Albert_Ruiz
Set-ExecutionPolicy -Scope Process Bypass
.\scripts\levantar.ps1 -Ambiente dev
```

Documentación completa en el repositorio: [README](https://github.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/blob/main/README.md) · [Informe técnico](https://github.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/blob/main/INFORME.md)
