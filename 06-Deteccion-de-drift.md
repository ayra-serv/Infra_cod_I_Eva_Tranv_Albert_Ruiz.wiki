# Detección y corrección de drift

El **drift** es la diferencia entre lo declarado en el código y el estado remoto, por un lado, y la infraestructura real, por otro. Ocurre cuando alguien cambia algo a mano fuera de Terraform.

## Demostración automatizada

```powershell
.\scripts\04-drift.ps1 -Ambiente dev            # con pausas para explicar cada paso
.\scripts\04-drift.ps1 -Ambiente dev -SinPausas # sin interacción
```

| Paso | Acción | Resultado obtenido en dev |
| :---: | :--- | :--- |
| 1 | `plan -detailed-exitcode` | ✅ `No changes` (código 0) |
| 2 | Cambio manual con AWS CLI: se abre RDP **3389 a 0.0.0.0/0** en el SG web y se cambia el tag `Environment` a `MODIFICADO-MANUAL` | Infraestructura distinta del código |
| 3 | `plan -refresh-only` | ✅ Detecta `aws_security_group.ec2["web"] has changed` y `aws_instance ... has changed` |
| 4 | `plan -detailed-exitcode` | ✅ Código 2: `0 to add, 2 to change, 0 to destroy` |
| 5 | `apply` | ✅ `0 added, 2 changed, 0 destroyed`: elimina la regla 3389 y restaura el tag |
| 6 | `plan -detailed-exitcode` | ✅ `No changes`: la infraestructura vuelve a coincidir con el código |

## Comandos clave

| Comando | Qué hace |
| :--- | :--- |
| `terraform plan -refresh-only` | Compara el estado con la nube **sin proponer cambios**: solo informa lo que cambió afuera |
| `terraform apply -refresh-only` | Acepta los cambios externos en el estado, si se quieren conservar |
| `terraform plan` / `apply` | Revierte la infraestructura a lo declarado en el código |
| `-detailed-exitcode` | Código 0 = sin cambios, 2 = hay cambios, 1 = error (útil en scripts y CI) |

![Detección y corrección de drift](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/07_drift.png)
