# Ambientes y variables (Ítem II)

Todas las diferencias entre ambientes viven en `env/<ambiente>.tfvars`. El código es único para los cuatro.

![Variables del ambiente dev](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/01_variables_tfvars.png)

## Matriz por ambiente

| Parámetro | dev | qa | staging | prod |
| :--- | :---: | :---: | :---: | :---: |
| Región | us-east-1 | us-east-1 | us-west-2 | us-west-2 |
| VPC | 10.0.0.0/16 | 10.10.0.0/16 | 10.30.0.0/16 | 10.20.0.0/16 |
| Zonas | 2 | 2 | 2 | 3 |
| EC2 web / backend | t3.micro / t3.micro | t3.micro / t3.micro | t3.micro / t3.small | t3.small / t3.small |
| Cantidad backends | 2 | 3 | 3 | 4 |
| RDS | db.t3.micro | db.t3.micro | db.t3.micro | db.t3.small |
| Multi-AZ / protección / NAT | no | no | no | **sí** |
| Backups (días) / snapshot final | 1 / no | 3 / sí | 3 / no | 7 / sí |
| Ingreso público ALB | 80 | 80 | 80 | 80, 443 |
| SSH administrativo | IP del ejecutor | no | no | no |
| **EC2 totales** | **3** | **4** | **4** | **5** |
| `plan` (recursos) | 39 | 41 | 41 | 57 |

## Tamaños de instancia

```hcl
tipos_instancia = {
  web        = "t3.micro"
  backend    = "t3.micro"
  base_datos = "db.t3.micro"
}
cantidad_backends = 2
```

- **Validación:** `alltrue()` + `regex()` limitan los tipos a los que permite el lab: EC2 de nano a large y RDS de micro a medium.
- **Zonas válidas:** los tipos elegidos alimentan `data.aws_ec2_instance_type_offerings` con `for_each`, y solo se usan zonas que ofrecen **todos** los tipos.
- **Política de prod:** una precondition impide instancias micro o nano en prod.

## Regiones

`region` se define en cada tfvars y la validación solo acepta `us-east-1` o `us-west-2`. La AMI y las zonas se resuelven por región con data sources, así que no hay IDs escritos a mano.

## Políticas de seguridad

```hcl
reglas_ingreso_publico = [
  { descripcion = "HTTP publico",  puerto = 80,  cidr_blocks = ["0.0.0.0/0"] },
  { descripcion = "HTTPS publico", puerto = 443, cidr_blocks = ["0.0.0.0/0"] }
]
habilitar_ssh_admin = false
cidrs_admin         = []   # vacío = IP pública de quien ejecuta
```

- Los SG de ALB y EC2 se refactorizaron a `for_each` sobre `["web", "api"]`, con bloques `dynamic`.
- Las validaciones exigen puertos entre 1 y 65535 y CIDR válidos (`flatten()` + `cidrhost()`).
- El SSH se restringe a `cidrs_admin` o a la IP detectada (`coalescelist()`).

## Política por ambiente (no parametrizable desde tfvars)

```hcl
politicas_ambiente = {
  dev     = { multi_az = false, proteccion_borrado = false, nat_gateway = false }
  qa      = { ... }
  staging = { ... }
  prod    = { multi_az = true,  proteccion_borrado = true,  nat_gateway = true }
}
politica = lookup(local.politicas_ambiente, var.environment, local.politicas_ambiente["staging"])
```

## Salvaguardas verificadas

![Validaciones del Ítem II](https://raw.githubusercontent.com/ayra-serv/Infra_cod_I_Eva_Tranv_Albert_Ruiz/main/capturas/dev/06b_validaciones_item2.png)

| Prueba | Resultado |
| :--- | :--- |
| `-var region=eu-west-1` | ❌ Rechazada por la validación de `variables.tf` |
| `t3.micro` en prod | ❌ `Politica corporativa violada` (precondition) |
| `dev.tfvars` sobre el workspace `qa` | ❌ `Workspace activo 'qa' no coincide con el ambiente configurado 'dev'` |
