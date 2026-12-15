# Objetos nuevos (Ítem I paso 5)

Se activan con una sola variable en el tfvars:

```hcl
incorporar_objetos_nuevos = true
```

El `plan` muestra **solo adiciones**, lo que demuestra que se incorporan sin tocar los recursos existentes:

```
Plan: 5 to add, 0 to change, 0 to destroy.
```

| Objeto | Recurso Terraform | Valor que aporta |
| :--- | :--- | :--- |
| Credenciales de la BD | `aws_secretsmanager_secret` + `_version` | Host, puerto, base de datos, usuario y contraseña en JSON (`jsonencode()`), centralizados para las aplicaciones |
| Manifiesto del despliegue | `aws_ssm_parameter` | JSON con ambiente, región, zonas, tamaños, URLs y reglas. Se verifica con `aws ssm get-parameter` |
| Alertas | `aws_sns_topic` | Destino de las notificaciones |
| Monitoreo | `aws_cloudwatch_metric_alarm` | Alarma sobre `UnHealthyHostCount` del target group de la API |

Ninguno requiere crear roles IAM, algo que el Learner Lab no permite. El secreto usa `recovery_window_in_days = 0` para que se pueda destruir y recrear sin conflictos de nombre.

> En el diseño original el manifiesto iba en un bucket S3. Se reemplazó por SSM porque el lab no permite administrar `aws_s3_bucket` con el provider AWS 6.x.

![Plan de los objetos nuevos](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/03a_plan_objetos_nuevos.png)

![Secrets Manager](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/consola/05_secrets_manager.png)

![Parameter Store](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/consola/06_ssm_parameter_manifiesto.png)

![Alarma CloudWatch](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/consola/07_cloudwatch_alarma.png)
