# Límites del Learner Lab

| Restricción del laboratorio | Riesgo | Cómo se respeta |
| :--- | :--- | :--- |
| Solo `us-east-1` y `us-west-2` | Error de acceso | `validation` en `var.region` |
| EC2 de nano a large; RDS de micro a medium | El lab termina las instancias | `validation` con `regex()` en `var.tipos_instancia` |
| **Máximo 9 EC2 corriendo por región**; con 20 o más la cuenta se **desactiva y se borra** | Pérdida total de la cuenta | `cantidad_backends` entre 1 y 4; ambientes repartidos en dos regiones; `02-desplegar.ps1` cancela el apply si se superaría el límite |
| No se pueden crear roles IAM | El apply falla | Se usa el perfil existente `LabInstanceProfile` |
| Una SCP niega `s3:GetBucketObjectLockConfiguration` | `aws_s3_bucket` falla con AccessDenied | Bucket del estado creado con AWS CLI y objeto nuevo en SSM en vez de S3 |
| Presupuesto de USD 50 | Cuenta desactivada | NAT y Multi-AZ solo en prod; destruir los ambientes al terminar |
| RDS no se detiene sola al cerrar la sesión | Sigue consumiendo presupuesto | `05-destruir.ps1` al cierre |
| Credenciales temporales por sesión | Fallos de autenticación | `00-verificar-entorno.ps1` comprueba la identidad antes de operar |
| El key pair `vockey` solo existe en `us-east-1` | Sin SSH en `us-west-2` | El acceso administrativo es por Session Manager (`LabInstanceProfile`) |

## Distribución de EC2 por región

| Región | Ambientes | EC2 |
| :--- | :--- | :---: |
| us-east-1 | dev (3) + qa (4) | 7 / 9 |
| us-west-2 | staging (4) + prod (5) | 9 / 9 |

> Recomendación: no mantener más de dos ambientes desplegados a la vez y ejecutar `05-destruir.ps1` al terminar.
