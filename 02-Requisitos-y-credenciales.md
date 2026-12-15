# Requisitos y credenciales

## Herramientas

| Herramienta | Versión mínima | Verificación |
| :--- | :--- | :--- |
| Terraform | 1.10 (por `use_lockfile` en S3) | `terraform version` |
| AWS CLI | v2 | `aws --version` |
| Git | cualquiera | `git --version` |
| PowerShell | Windows PowerShell 5.1 o PowerShell 7 | `$PSVersionTable` |

`.\scripts\00-verificar-entorno.ps1` revisa todo esto automáticamente.

## Credenciales del Learner Lab

Las credenciales del laboratorio son **temporales** y cambian con cada sesión.

1. En AWS Academy: **Start Lab**, y esperar a que el indicador de AWS quede en verde.
2. **AWS Details** → **AWS CLI: Show**.
3. Copiar el bloque completo `[default]`: `aws_access_key_id`, `aws_secret_access_key` y `aws_session_token`.
4. Pegarlo en el archivo de credenciales y guardar:

```powershell
notepad $env:USERPROFILE\.aws\credentials
```

5. Verificar:

```powershell
aws sts get-caller-identity
```

> ⚠️ No subas nunca las credenciales al repositorio ni las compartas. Si la sesión del lab vence, repite los pasos 1 a 4.

## Política de ejecución de scripts

Si Windows bloquea los scripts `.ps1`, habilita su ejecución solo para la sesión actual:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
```
