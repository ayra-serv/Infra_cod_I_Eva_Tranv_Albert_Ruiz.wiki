# Backend y estado remoto

El estado de Terraform se guarda en **S3**, no en un archivo local. Así no se pierde si cambias de equipo; ese fue justamente el problema de la Evaluación Parcial 3.

## Configuración

`versions.tf` declara un backend con configuración parcial, porque el bloque `backend` no admite variables:

```hcl
terraform {
  required_version = ">= 1.10.0"
  backend "s3" {}
}
```

`backend.hcl` (versionado en el repositorio):

```hcl
bucket       = "auy1103-tfstate-eaa3ed8e"
key          = "plataforma/terraform.tfstate"
region       = "us-east-1"
encrypt      = true
use_lockfile = true
```

```powershell
terraform init -backend-config=backend.hcl
```

## El bucket

`scripts/01-backend.ps1` lo crea con AWS CLI y es idempotente: si el bucket ya existe, solo vuelve a asegurar su configuración.

| Característica | Para qué |
| :--- | :--- |
| Versionado | Recuperar versiones anteriores del estado |
| Cifrado AES256 | El estado contiene contraseñas y ARNs |
| Bloqueo de acceso público | El estado nunca queda expuesto |
| Sufijo aleatorio en el nombre | Nombre global único sin exponer el ID de cuenta |
| `use_lockfile = true` | Impide dos `apply` simultáneos sobre el mismo estado |

**¿Por qué AWS CLI y no Terraform?**
1. El backend no puede administrar el bucket que lo contiene (dependencia circular).
2. En el Learner Lab, Terraform no puede administrar `aws_s3_bucket` (ver [Resolución de problemas](09-Resolucion-de-problemas)).

## Un estado por ambiente (workspaces)

```
s3://auy1103-tfstate-eaa3ed8e/
├── env:/dev/plataforma/terraform.tfstate
├── env:/qa/plataforma/terraform.tfstate
├── env:/staging/plataforma/terraform.tfstate
└── env:/prod/plataforma/terraform.tfstate
```

Una precondition en `network.tf` exige que el workspace activo coincida con `var.environment`.

![Estado remoto del workspace dev en S3](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/consola/08_s3_estado_remoto_dev.png)

![terraform state list](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/05_terraform_state_list.png)
