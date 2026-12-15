# Guía de despliegue

## Un solo comando

```powershell
.\scripts\levantar.ps1 -Ambiente dev
```

Ejecuta en orden: verificación del entorno → backend S3 → `plan` + `apply` → verificación.

## Scripts

| Script | Qué hace |
| :--- | :--- |
| `00-verificar-entorno.ps1` | Herramientas, credenciales (`sts get-caller-identity`) y EC2 corriendo por región |
| `01-backend.ps1` | Crea o verifica el bucket S3 del estado (versionado, cifrado, privado) y genera `backend.hcl` |
| `02-desplegar.ps1 -Ambiente X [-SoloPlan] [-AutoAprobar]` | `init` → `workspace select -or-create` → `fmt` → `validate` → `plan -out` → control del límite de EC2 → `apply` |
| `03-verificar.ps1 -Ambiente X` | Outputs, `state list`, HTTP 200 en los ALB con balanceo, EC2, RDS y objetos nuevos por AWS CLI |
| `04-drift.ps1 -Ambiente X [-SinPausas]` | Demostración guiada de detección y corrección de drift |
| `05-destruir.ps1 -Ambiente X [-AutoAprobar]` | `destroy`. En prod, primero levanta `deletion_protection` de forma controlada |
| `06-capturas.ps1 -Ambiente X` | Capturas PNG a 2× de variables, plan, apply, outputs, state, verificación, drift, status y portal |
| `07-status.ps1 -Ambiente X` | **Status del despliegue**: versión, backend, workspaces, estado remoto, `state list`, `plan` sin cambios, outputs, recursos en AWS etiquetados por Terraform y cronología de comandos |

### Evidencia de que todo se desplegó con Terraform

```powershell
.\scripts\07-status.ps1 -Ambiente dev
.\scripts\06-capturas.ps1 -Ambiente dev   # genera capturas/dev/09a y 09b
```

Toda la salida queda en `evidencias/`. Esa carpeta no se sube al repositorio porque contiene ARNs e IDs de la cuenta.

## Comandos equivalentes sin scripts

```powershell
terraform init -backend-config=backend.hcl
terraform workspace select -or-create dev
terraform fmt -check -recursive
terraform validate
terraform plan  -var-file=env/dev.tfvars -out=tfplan-dev
terraform apply tfplan-dev
terraform output
terraform state list
terraform plan  -var-file=env/dev.tfvars -refresh-only     # detectar drift
terraform destroy -var-file=env/dev.tfvars
```

## Guion para la evaluación

> Antes de empezar, deja `incorporar_objetos_nuevos = false` en `env/dev.tfvars`.

1. **Ítem I: ejecución.** `levantar.ps1 -Ambiente dev`. Mostrar los outputs, el portal en el navegador y la consola de AWS.
2. **Ítem I: objetos nuevos.** Cambiar a `incorporar_objetos_nuevos = true` y ejecutar `02-desplegar.ps1 -Ambiente dev`. El plan muestra solo adiciones: `5 to add, 0 to change, 0 to destroy`.
3. **Drift.** `04-drift.ps1 -Ambiente dev`.
4. **Ítem II.** `02-desplegar.ps1 -Ambiente qa -SoloPlan` y `-Ambiente prod -SoloPlan` para comparar tamaños, regiones y políticas. Si hay tiempo, `02-desplegar.ps1 -Ambiente staging` despliega en `us-west-2`.
5. **Cierre del ciclo de vida.** `05-destruir.ps1` en cada ambiente desplegado.

## Tiempos de referencia (dev, medidos)

| Operación | Tiempo |
| :--- | :--- |
| `apply` inicial (39 recursos) | ~10 min (la RDS sola tarda 7 min 55 s) |
| Objetos nuevos (5 recursos) | ~10 s |
| Reemplazo de la EC2 web | ~2 min + health check |
| Demostración de drift | ~2 min |
