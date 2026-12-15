# Resolución de problemas

Incidencias reales encontradas durante el proyecto y cómo se resolvieron. El detalle completo está en la sección 10 del [informe](https://github.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/blob/main/INFORME.md).

| # | Síntoma | Causa | Solución |
| :---: | :--- | :--- | :--- |
| 1 | El tamaño de instancia no cambiaba al editar `tipo_instancia` | La variable estaba declarada pero ningún recurso la usaba | Variable objeto `tipos_instancia` usada en EC2 y RDS |
| 2 | Riesgo de elegir una zona sin el tipo de instancia | El filtro aceptaba zonas que ofrecían solo uno de los tipos | Un data source por tipo (`for_each`) + `alltrue()` |
| 3 | El estado de la EP3 se perdió | Estado local sin backend | Backend S3 versionado y cifrado, con bloqueo |
| 4 | Riesgo de superar 9 EC2 por región | 4 ambientes en una sola región ≈ 16 EC2 | Dos regiones + control previo en el script |
| 5 | `destroy` de prod imposible | `deletion_protection` y `prevent_destroy` no admiten variables | `forzar_desproteccion` aplicada por `05-destruir.ps1` |
| 6 | `user_data` roto al clonar en Windows | Conversión LF→CRLF | `.gitattributes` fuerza LF en `*.tftpl`, `*.tf` y `*.sh` |
| 7 | Credenciales y datos personales en las evidencias de la EP3 | Capturas y documentos sin filtrar | `evidencias/` excluida y capturas con enmascarado |
| 8 | `AccessDenied` en `s3:GetBucketObjectLockConfiguration` | Una SCP del lab niega esa lectura, y el provider AWS 6.x la hace al crear cualquier `aws_s3_bucket` | Bucket del estado con AWS CLI; manifiesto en SSM en vez de S3 |
| 9 | El portal mostraba "Evaluación Parcial N° 3" | Plantilla heredada | Plantilla actualizada con región y tipo de instancia desde las variables |
| 10 | `04-drift.ps1` fallaba sin una persona presente | `Read-Host` en una sesión no interactiva | Parámetro `-SinPausas` |
| 11 | Captura del portal: `net::ERR_BLOCKED_BY_CLIENT` | Política local del navegador automatizado | Se descarga el HTML real del ALB y se renderiza localmente |
| 12 | Línea suelta al inicio de algunas capturas recortadas | En PowerShell, `0..-1` devuelve el primer y el último elemento | Cabecera vacía cuando el inicio es 0; se regeneraron todas las capturas |

## Errores frecuentes

| Mensaje | Qué hacer |
| :--- | :--- |
| `Workspace activo 'X' no coincide con el ambiente configurado 'Y'` | `terraform workspace select Y` o usar `env/X.tfvars` |
| `ExpiredToken` / `InvalidClientTokenId` | Las credenciales del lab vencieron: vuelve a copiarlas (ver [Requisitos](02-Requisitos-y-credenciales)) |
| `Error acquiring the state lock` | Otro proceso usa el estado. Espera, o si quedó colgado: `terraform force-unlock <ID>` |
| `Backend initialization required` | `terraform init -backend-config=backend.hcl -reconfigure` |
| Target group en `unhealthy` justo después del apply | Normal durante 1–2 min mientras arranca el `user_data`. `03-verificar.ps1` espera hasta 5 min |
| `Politica corporativa violada` | Prod no admite micro ni nano: usa `t3.small` o superior en `prod.tfvars` |

## Técnicas de depuración

`terraform validate` · `terraform fmt -check` · `plan -detailed-exitcode` · `plan -refresh-only` · `terraform console` · `TF_LOG=DEBUG` · AWS CLI para contrastar con la nube.
