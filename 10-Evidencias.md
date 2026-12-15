# Evidencias

Despliegue real en **dev** (`us-east-1`) el 15-12-2026. Capturas en alta resolución (2×). El ID de cuenta, el usuario y la IP de administración están enmascarados.

## Resumen de resultados

| Verificación | Resultado |
| :--- | :--- |
| `terraform validate` | ✅ `Success! The configuration is valid.` |
| `apply` inicial | ✅ `39 added` |
| Objetos nuevos | ✅ `5 added, 0 changed, 0 destroyed` |
| Portal y API por ALB | ✅ HTTP 200, el balanceo alterna entre 2 backends en zonas distintas |
| Drift | ✅ 2 discrepancias detectadas y corregidas; plan final sin cambios |
| `plan` de qa / staging / prod | ✅ 41 / 41 / 57 recursos, sin errores |
| Salvaguardas | ✅ Región, política de prod y workspace rechazados correctamente |
| Status de Terraform | ✅ 44 recursos en el estado; 35 en AWS con `GestionadoPor=Terraform` |
| `destroy` | ✅ `44 destroyed`; estado vacío y 0 recursos en AWS |

## Status del despliegue con Terraform

Evidencia consolidada generada con `scripts/07-status.ps1 -Ambiente dev`:
- `terraform version`, el backend S3, los workspaces y el estado remoto (`serial 9`, 44 recursos).
- `terraform state list`: 48 elementos.
- `terraform plan -detailed-exitcode`: **sin cambios, código 0**.
- `terraform output`.
- **35 recursos en AWS con la etiqueta `GestionadoPor=Terraform`**.
- La cronología real de los comandos ejecutados.

### Estado de Terraform
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/09a_status_terraform.png)

### Recursos en AWS gestionados por Terraform y cronología de comandos
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/09b_status_recursos_aws.png)

## Terraform

### Variables (`env/dev.tfvars`)
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/01_variables_tfvars.png)

### Plan del despliegue inicial
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/02a_plan_despliegue.png)

### Apply del despliegue inicial
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/02b_apply_despliegue.png)

### Plan y apply de los objetos nuevos
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/03a_plan_objetos_nuevos.png)
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/03b_apply_objetos_nuevos.png)

### Modificación con reemplazo controlado
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/03c_plan_actualizacion.png)

### Outputs
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/04_terraform_output.png)

### Verificación
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/06_verificacion.png)

### Portal web y API por los ALB
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/08a_portal_web_alb.png)
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/08b_api_backend_alb.png)

### Cierre del ciclo de vida: `terraform destroy`
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/10a_terraform_destroy.png)

### Verificación posterior al destroy
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/10b_verificacion_post_destroy.png)

## Consola de AWS

### EC2: instancias
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/consola/01_ec2_instancias.png)

### Balanceadores de carga
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/consola/02_load_balancers.png)

### Target group API: destinos healthy
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/consola/03_target_group_api_healthy.png)

### RDS
![](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/consola/04_rds_base_datos.png)

Las capturas de Secrets Manager, SSM, CloudWatch y S3 están en [Objetos nuevos](07-Objetos-nuevos) y [Backend y estado remoto](05-Backend-y-estado-remoto). La de drift está en [Detección de drift](06-Deteccion-de-drift).
