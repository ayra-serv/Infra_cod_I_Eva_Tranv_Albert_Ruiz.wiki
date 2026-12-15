# Arquitectura

```mermaid
flowchart TD
    User["Cliente / Navegador"] -->|"HTTP :80"| ALB_Web["ALB Web"]
    User -->|"HTTP :80"| ALB_API["ALB API"]
    subgraph VPC ["VPC por ambiente (terraform-aws-modules/vpc/aws)"]
        ALB_Web --> EC2_Web["EC2 portal web"]
        ALB_API --> EC2_Back["EC2 backends 1..N"]
        EC2_Back -->|"MySQL :3306"| RDS["RDS MySQL 8.0"]
        NAT["NAT Gateway (solo prod)"]
    end
    RDS -.-> SM["Secrets Manager: credenciales"]
    SSM["SSM Parameter: manifiesto"]
    ALB_API -.->|"UnHealthyHostCount"| CW["Alarma CloudWatch + SNS"]
    State[("S3 tfstate: versionado, cifrado, lockfile")]
```

## Componentes

| Capa | Recursos | Implementación |
| :--- | :--- | :--- |
| Red | VPC, subredes públicas, privadas y de datos, IGW, NAT condicional | Módulo del registro `terraform-aws-modules/vpc/aws ~> 5.8` |
| Seguridad | Security Groups de ALB, EC2 y RDS | `for_each` sobre `["web", "api"]` + bloques `dynamic` alimentados por variables |
| Cómputo | 1 EC2 web + N EC2 backend (Amazon Linux 2023, IMDSv2) | Módulo local `modules/servidor`, reutilizado dos veces |
| Balanceo | 2 ALB, target groups y listeners HTTP | `alb.tf` |
| Datos | RDS MySQL 8.0 | `database.tf` |
| Objetos nuevos | Secrets Manager, SSM Parameter, SNS, CloudWatch | `nuevos_objetos.tf` |
| Estado | Bucket S3 con versionado, cifrado y bloqueo público | `scripts/01-backend.ps1` + `backend "s3"` |

## Estructura del repositorio

```
├── env/                  # dev.tfvars, qa.tfvars, staging.tfvars, prod.tfvars
├── modules/servidor/     # Módulo local de EC2
├── scripts/              # 00..06 + levantar.ps1
├── templates/            # user_data (templatefile)
├── capturas/dev/         # Evidencias en alta resolución (+ consola/)
├── versions.tf           # Providers y backend S3
├── variables.tf          # Variables con validaciones
├── locals.tf             # Nombres, tags, políticas por ambiente, subredes
├── data.tf               # AMI, zonas, oferta de tipos EC2, IP del ejecutor
├── network.tf            # Guardas, módulo VPC y Security Groups
├── compute.tf  alb.tf  database.tf  nuevos_objetos.tf  outputs.tf
├── backend.hcl           # Configuración parcial del backend S3
├── README.md             # Guía de uso
└── INFORME.md            # Informe técnico de la evaluación
```

## Módulo del registro público

`terraform-aws-modules/vpc/aws` se eligió por estas razones:
- Es un módulo **verificado** y ampliamente adoptado.
- Reemplaza más de 20 recursos de red escritos a mano.
- Permite activar el NAT de forma condicional, solo en prod, para cuidar el presupuesto.
- Crea el grupo de subredes de RDS.

La versión está acotada con `~> 5.8` y bloqueada en `.terraform.lock.hcl`.

## Módulo local `modules/servidor`

Encapsula la creación homogénea de EC2:
- IMDSv2 obligatorio.
- `user_data` generado con `templatefile()`.
- Distribución entre subredes con `element()`.
- Nombres con `format("%s-%02d")`.

Se reutiliza tanto para el portal web como para los backends.
