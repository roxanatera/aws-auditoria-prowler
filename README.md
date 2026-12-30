# Auditoría de seguridad de una cuenta AWS con Prowler
# AWS Account Security Audit with Prowler

> Proyecto personal de seguridad cloud · Personal cloud security project
> **Julia Natera** · Estudiante de Ciberseguridad (EUSA) · Orientación SOC / Blue Team · Cybersecurity student (EUSA), SOC / Blue Team oriented

---

## 🇪🇸 Español

### Descripción

Auditoría de seguridad completa de una cuenta AWS personal usando **[Prowler](https://docs.prowler.com)**, una herramienta open source de CSPM (Cloud Security Posture Management). El objetivo del proyecto es **documentar el antes y el después**: realizar una auditoría inicial, corregir los fallos más importantes detectados y volver a auditar para demostrar la mejora.

### Fase 1: aseguramiento previo de la cuenta

Antes de auditar, se dejó la cuenta en una línea base razonable:

| Control | Estado |
|---|---|
| MFA en el usuario root | ✅ Aplicación autenticadora (virtual) |
| Sin claves de acceso en root | ✅ 0 claves (solo acceso por consola con MFA) |
| Usuario IAM de trabajo (`julia-admin`) | ✅ Creado con MFA, sin claves de acceso, permisos por grupo |

![Dashboard de IAM con recomendaciones de seguridad](img/01-iam-dashboard-security.png)

### Fase 2: primera auditoría ("antes")

Ejecutada desde **AWS CloudShell** con el usuario `julia-admin`, en la región **`eu-south-2`** (España), instalando Prowler CLI con `uv`:

![Instalación de Prowler con uv](img/03-instalacion-prowler.png)

```bash
aws sts get-caller-identity --query Arn --output text   # verificar identidad (no root)
sudo bash
adduser prowler
su prowler
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env
uv tool install --python 3.12 prowler
cd /tmp
prowler aws --region eu-south-2
```

![Ejecución de Prowler](img/04-prowler-inicio.png)

**Resultados de la auditoría inicial:**

| Resultado | Hallazgos | % |
|---|---|---|
| ✅ Passed | 175 | 66,29 % |
| ❌ Failed | **83** | **31,44 %** |
| Manual | 6 | 2,27 % |

![Resumen de resultados](img/05-prowler-resultados.png)

Principales servicios con fallos (Fase "antes"): **IAM (44, con 2 críticos y 25 altos)**, CloudWatch (15), CloudTrail (3, 1 alto), GuardDuty (2, altos), Config (2, 1 alto), Access Analyzer, Backup, Bedrock, DRS, Inspector...

Conforme a marcos de cumplimiento, la cuenta se aleja de las buenas prácticas: p. ej. `AWS_ACCOUNT_SECURITY_ONBOARDING` con un 69,57 % de fallos o `AWS_FOUNDATIONAL_TECHNICAL_REVIEW` con un 70 %.

![Estado de compliance por frameworks](img/06-prowler-compliance-frameworks.png)

Los informes completos (HTML, CSV y JSON-OCSF) se generaron en `/tmp/output/` y se descargaron con *Actions → Download file*:

![Descarga desde CloudShell](img/09-cloudshell-download.png)

### Fase 3: correcciones

| # | Corrección aplicada | Check de Prowler | Sev. | Antes → después |
|---|---|---|---|---|
| 1 | Usuario de prueba `roxana`: clave de acceso eliminada, consola deshabilitada y fuera del grupo `admin` | `iam_user_mfa_enabled_console_access`, `iam_administrator_access_with_mfa` y afines | Alta | FAIL → **PASS** |
| 2 | `AdministratorAccess` retirada del grupo `Developers` | `iam_group_administrator_access_policy` (`Developers`) | Alta | FAIL → **PASS** |
| 3 | Trail multirregión de CloudTrail con validación de ficheros | `cloudtrail_multi_region_enabled` | Alta | FAIL → **PASS** |
| 4 | IAM Access Analyzer (acceso externo) en `eu-south-2` | `accessanalyzer_enabled` | Baja | FAIL → **PASS** |
| 5 | Presupuesto mensual de 5 $ y presupuesto de gasto cero | Ninguno: medida propia de control de gasto | – | Creado |

**1. Usuario de prueba con privilegios de administración**

`roxana` llevaba más de un año sin usarse, pero conservaba una clave de acceso y pertenecía al grupo `admin`:

![Grupo admin antes de la limpieza, con roxana como miembro](img/17-admin-group-antes.png)

![Usuario roxana con la consola deshabilitada](img/18-roxana-hardening.png)

Comprobación intermedia, con 5 fallos todavía abiertos:

![Verificación intermedia](img/16-verificacion-intermedia.png)

Comprobación final de los 4 checks de esta corrección, sin fallos:

![Verificación de las correcciones IAM](img/13-verificacion-iam.png)

**2. Privilegio mínimo en `Developers`**

![Grupo Developers sin políticas adjuntas](img/24-developers-sin-admin.png)

**3. Registro de actividad con CloudTrail**

![Trail multirregión con registro y validación activados](img/20-cloudtrail-trail.png)

**4. Detección de accesos externos con Access Analyzer**

![Access Analyzer activo en eu-south-2](img/21-access-analyzer.png)

**5. Control de gasto**

![Presupuestos creados](img/22-presupuestos.png)

#### Incidente durante las correcciones

Al corregir permisos se retiró por error a `julia-admin` del grupo `admin`, su única fuente de permisos de administración. El usuario ya no podía volver a añadirse al grupo y hubo que recuperar el acceso con root. **Lección:** antes de retirar permisos hay que comprobar qué usuario se está editando y que exista otra vía de administración.

![Usuario julia-admin retirado del grupo por error](img/14-rescate-incidente.png)

### Fase 4: segunda auditoría ("después")

Mismo comando y misma región, el mismo día:

| Resultado | Antes | Después |
|---|---|---|
| ✅ Passed | 175 (66,29 %) | 203 (68,12 %) |
| ❌ Failed | 83 (31,44 %) | 89 (29,87 %) |
| Manual | 6 | 6 |
| **Total de hallazgos** | **264** | **298** |

| Severidad de los fallos | Antes | Después |
|---|---|---|
| Crítica | 2 | 2 |
| Alta | 32 | 28 |
| Media | 37 | 39 |
| Baja | 12 | 20 |

**¿Por qué hay más fallos si la cuenta ha mejorado?** Porque Prowler evalúa cada recurso existente, y ahora hay recursos nuevos:

- **13 fallos del "antes" ya no aparecen**, 5 de ellos altos. Uno de los 13 (uso de Bedrock por `julia-admin`) cambió por la actividad del usuario, no por una corrección.
- **Hay 19 fallos nuevos**: 7 de CloudTrail, 10 de S3, 1 de Access Analyzer y 1 de IAM. Casi todos piden endurecer el trail y su bucket (cifrado KMS, versionado, registro de accesos...), que antes no existían.
- **70 fallos continúan abiertos.**

El recuento total, por sí solo, no mide bien la mejora: hay que mirar qué se ha corregido y qué riesgo queda.

![Marcos de cumplimiento tras la segunda auditoría](img/23-compliance-despues.png)

### Seguimiento: el hallazgo de Access Analyzer

Access Analyzer detectó un acceso externo activo: el proveedor SAML de IAM Identity Center, un servicio activado en el pasado y sin ningún usuario. Como no se utilizaba, se eliminó la instancia de Identity Center para reducir la superficie de ataque. Ya no quedan hallazgos activos, y `accessanalyzer_enabled_without_findings` pasa de FAIL a **PASS**. Esta comprobación es posterior a la segunda auditoría, así que no está incluida en sus cifras.

![Check de Access Analyzer sin hallazgos activos](img/25-access-analyzer-pass.png)

### Fase 5: tercera auditoría

Al día siguiente apliqué tres mejoras gratuitas que habían quedado pendientes:

| # | Corrección aplicada | Check de Prowler | Sev. | Antes → después |
|---|---|---|---|---|
| 6 | Bloqueo del acceso público de S3 en toda la cuenta | `s3_account_level_public_access_blocks` | Alta | FAIL → **PASS** |
| 7 | Política de contraseñas: 14 caracteres, complejidad y sin repetir las 24 últimas | `iam_password_policy_*` (6 checks) | Media / baja | FAIL → **PASS** |
| 8 | 16 roles de prácticas sin uso eliminados, 15 de ellos señalados por Prowler | `iam_role_cross_service_confused_deputy_prevention` | Alta | 16 → **1** |

![Bloqueo de S3 y política de contraseñas](img/26-s3-y-contrasenas.png)

Antes de borrar los roles comprobé su último uso y que no quedaran instancias EC2, bases de datos RDS ni clústeres EKS en ninguna región habilitada.

| Severidad de los fallos | 1.ª auditoría | 2.ª auditoría | 3.ª auditoría |
|---|---|---|---|
| Crítica | 2 | 2 | 2 |
| Alta | 32 | 28 | **14** |
| Media | 37 | 39 | 39 |
| Baja | 12 | 20 | 24 |
| **Total de fallos** | **83** | **89** | **79** |
| Total de hallazgos | 264 | 298 | 227 |

![Resultados de la tercera auditoría](img/28-tercera-auditoria.png)

- **Los fallos altos bajan a menos de la mitad** respecto a la primera auditoría.
- **El total de hallazgos también baja**, porque Prowler ya no evalúa los roles eliminados. Por eso hay menos comprobaciones superadas (142) sin que la cuenta haya empeorado.
- **De los 18 fallos nuevos, 17 vienen del [laboratorio de CloudTrail y Wazuh](https://github.com/roxanatera/cloudtrail-wazuh)**: su trail, su bucket y su usuario de lectura. Ese trail sustituyó a `trail-auditoria`.

### Cierre del laboratorio

Al terminar eliminé los recursos temporales: el trail, los dos buckets de registros y el usuario de lectura de Wazuh con su clave y su política. Se conservan Access Analyzer, los presupuestos, el bloqueo de S3 y la política de contraseñas.

**Consecuencia asumida:** sin un trail, `cloudtrail_multi_region_enabled` vuelve a fallar. La cuenta conserva los 90 días de eventos de gestión de *Event history*; en una cuenta en producción, el trail debería seguir activo. No he repetido la auditoría después de esta limpieza.

### Riesgos abiertos

| Hallazgo | Sev. | Decisión |
|---|---|---|
| `iam_aws_attached_policy_no_administrative_privileges` | **Crítica** | Aceptado: `AdministratorAccess` sigue en el grupo `admin`, cuyo único miembro es `julia-admin`, con MFA |
| `iam_root_hardware_mfa_enabled` | **Crítica** | Aceptado: root usa MFA virtual; el check exige una llave física |
| `iam_group_administrator_access_policy` (`admin`) | Alta | Aceptado por el mismo motivo que el primero |
| `cloudtrail_multi_region_enabled` | Alta | Aceptado: el trail se eliminó al cerrar el laboratorio |
| `guardduty_is_enabled`, `securityhub_enabled` | Alta | No activados: son servicios de pago tras el periodo de prueba |
| `iam_role_cross_service_confused_deputy_prevention` (1) | Alta | Aceptado: es el rol de una función Lambda que se conserva |
| `iam_password_policy_expires_passwords_within_90_days_or_less` | Media | Aceptado: con MFA y contraseñas largas, la caducidad periódica aporta poco |

### Estructura del repositorio

```
├── README.md            # este documento / this document
├── img/                 # capturas con datos sensibles tapados
└── informes/            # informes Prowler (excluidos del repo: contienen datos de la cuenta)
```

### Nota de seguridad / privacidad

- Los informes de Prowler contienen el identificador de la cuenta AWS, por lo que **no se publican** en el repositorio (`.gitignore`).
- En las capturas se ha tapado con negro opaco cualquier dato sensible: ID de cuenta, correo, IDs de usuario.

---

## 🇬🇧 English

### Overview

Full security audit of a personal AWS account using **[Prowler](https://docs.prowler.com)**, an open source CSPM tool. The project goal is to **document the before and after**: run an initial audit, fix the most important findings, and re-audit to demonstrate the improvement.

### Phase 1: account baseline hardening

Before auditing, the account was placed on a reasonable baseline:

| Control | Status |
|---|---|
| MFA on root user | ✅ Authenticator app (virtual) |
| No access keys on root | ✅ 0 keys (console access with MFA only) |
| Working IAM user (`julia-admin`) | ✅ Created with MFA, no access keys, permissions via group |

![IAM Dashboard security recommendations](img/01-iam-dashboard-security.png)

### Phase 2: first audit ("before")

Run from **AWS CloudShell** with the `julia-admin` IAM user, in the **`eu-south-2`** (Spain) region, installing the Prowler CLI with `uv`:

![Prowler installation with uv](img/03-instalacion-prowler.png)

```bash
aws sts get-caller-identity --query Arn --output text   # verify identity (not root)
sudo bash
adduser prowler
su prowler
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env
uv tool install --python 3.12 prowler
cd /tmp
prowler aws --region eu-south-2
```

![Prowler run](img/04-prowler-inicio.png)

**Initial audit results:**

| Result | Findings | % |
|---|---|---|
| ✅ Passed | 175 | 66.29% |
| ❌ Failed | **83** | **31.44%** |
| Manual | 6 | 2.27% |

![Results overview](img/05-prowler-resultados.png)

Main services with failures ("before" phase): **IAM (44, including 2 critical and 25 high)**, CloudWatch (15), CloudTrail (3, 1 high), GuardDuty (2, high), Config (2, 1 high), Access Analyzer, Backup, Bedrock, DRS, Inspector...

Regarding compliance frameworks, the account deviates from best practices: e.g. `AWS_ACCOUNT_SECURITY_ONBOARDING` with 69.57% of failures or `AWS_FOUNDATIONAL_TECHNICAL_REVIEW` with 70%.

![Compliance frameworks status](img/06-prowler-compliance-frameworks.png)

The full reports (HTML, CSV and JSON-OCSF) were generated under `/tmp/output/` and downloaded via *Actions → Download file*:

![CloudShell download](img/09-cloudshell-download.png)

### Phase 3: fixes

| # | Fix applied | Prowler check | Sev. | Before → after |
|---|---|---|---|---|
| 1 | Test user `roxana`: access key deleted, console access disabled, removed from the `admin` group | `iam_user_mfa_enabled_console_access`, `iam_administrator_access_with_mfa` and related | High | FAIL → **PASS** |
| 2 | `AdministratorAccess` removed from the `Developers` group | `iam_group_administrator_access_policy` (`Developers`) | High | FAIL → **PASS** |
| 3 | Multi-region CloudTrail trail with log file validation | `cloudtrail_multi_region_enabled` | High | FAIL → **PASS** |
| 4 | IAM Access Analyzer (external access) in `eu-south-2` | `accessanalyzer_enabled` | Low | FAIL → **PASS** |
| 5 | $5 monthly budget and zero-spend budget | None: additional cost control | – | Created |

**1. Test user with administrator privileges**

`roxana` had not been used for over a year, but still had an access key and belonged to the `admin` group:

![Admin group before cleanup, with roxana as a member](img/17-admin-group-antes.png)

![User roxana with console access disabled](img/18-roxana-hardening.png)

Intermediate check, with 5 failures still open:

![Intermediate verification](img/16-verificacion-intermedia.png)

Final check of the 4 checks covered by this fix, with no failures:

![IAM fixes verification](img/13-verificacion-iam.png)

**2. Least privilege for `Developers`**

![Developers group with no attached policies](img/24-developers-sin-admin.png)

**3. Activity logging with CloudTrail**

![Multi-region trail with logging and validation enabled](img/20-cloudtrail-trail.png)

**4. External access detection with Access Analyzer**

![Access Analyzer active in eu-south-2](img/21-access-analyzer.png)

**5. Cost control**

![Budgets created](img/22-presupuestos.png)

#### Incident during remediation

While fixing permissions, `julia-admin` was mistakenly removed from the `admin` group, its only source of administrator permissions. The user could no longer add itself back, so access had to be recovered with root. **Lesson:** before removing permissions, check which user is being edited and that another administrative path exists.

![User julia-admin removed from the group by mistake](img/14-rescate-incidente.png)

### Phase 4: second audit ("after")

Same command and region, on the same day:

| Result | Before | After |
|---|---|---|
| ✅ Passed | 175 (66.29%) | 203 (68.12%) |
| ❌ Failed | 83 (31.44%) | 89 (29.87%) |
| Manual | 6 | 6 |
| **Total findings** | **264** | **298** |

| Severity of failures | Before | After |
|---|---|---|
| Critical | 2 | 2 |
| High | 32 | 28 |
| Medium | 37 | 39 |
| Low | 12 | 20 |

**Why are there more failures if the account has improved?** Because Prowler evaluates every existing resource, and there are now new ones:

- **13 failures from the "before" scan are gone**, 5 of them high. One of the 13 (Bedrock usage by `julia-admin`) changed because of user activity, not because of a fix.
- **There are 19 new failures**: 7 from CloudTrail, 10 from S3, 1 from Access Analyzer and 1 from IAM. Most ask for further hardening of the trail and its bucket (KMS encryption, versioning, access logging...), which did not exist before.
- **70 failures remain open.**

The total count alone is not a good measure of improvement: what matters is what was fixed and what risk remains.

![Compliance frameworks after the second audit](img/23-compliance-despues.png)

### Follow-up: the Access Analyzer finding

Access Analyzer detected one active external access: the SAML provider of IAM Identity Center, a service enabled in the past and with no users. As it was not in use, the Identity Center instance was deleted to reduce the attack surface. There are no active findings left, and `accessanalyzer_enabled_without_findings` went from FAIL to **PASS**. This check was run after the second audit, so it is not included in its figures.

![Access Analyzer check with no active findings](img/25-access-analyzer-pass.png)

### Phase 5: third audit

The next day I applied three free improvements that were still pending:

| # | Fix applied | Prowler check | Sev. | Before → after |
|---|---|---|---|---|
| 6 | S3 public access blocked for the whole account | `s3_account_level_public_access_blocks` | High | FAIL → **PASS** |
| 7 | Password policy: 14 characters, complexity and no reuse of the last 24 | `iam_password_policy_*` (6 checks) | Medium / low | FAIL → **PASS** |
| 8 | 16 unused lab roles deleted, 15 of them flagged by Prowler | `iam_role_cross_service_confused_deputy_prevention` | High | 16 → **1** |

![S3 public access block and password policy](img/26-s3-y-contrasenas.png)

Before deleting the roles, I checked when they were last used and that no EC2 instances, RDS databases or EKS clusters remained in any enabled region.

| Severity of failures | 1st audit | 2nd audit | 3rd audit |
|---|---|---|---|
| Critical | 2 | 2 | 2 |
| High | 32 | 28 | **14** |
| Medium | 37 | 39 | 39 |
| Low | 12 | 20 | 24 |
| **Total failures** | **83** | **89** | **79** |
| Total findings | 264 | 298 | 227 |

![Third audit results](img/28-tercera-auditoria.png)

- **High-severity failures dropped by more than half** compared with the first audit.
- **Total findings also dropped**, because Prowler no longer evaluates the deleted roles. That is why there are fewer passed checks (142), even though the account has not got worse.
- **17 of the 18 new failures come from the [CloudTrail and Wazuh lab](https://github.com/roxanatera/cloudtrail-wazuh)**: its trail, bucket and read-only user. That trail replaced `trail-auditoria`.

### Closing the lab

When finished, I deleted the temporary resources: the trail, both log buckets and the Wazuh read-only user with its key and policy. Access Analyzer, the budgets, the S3 block and the password policy remain in place.

**Accepted consequence:** without a trail, `cloudtrail_multi_region_enabled` fails again. The account still has the 90 days of management events in *Event history*; in a production account, the trail should stay active. I have not repeated the audit after this cleanup.

### Open risks

| Finding | Sev. | Decision |
|---|---|---|
| `iam_aws_attached_policy_no_administrative_privileges` | **Critical** | Accepted: `AdministratorAccess` remains on the `admin` group, whose only member is `julia-admin`, with MFA |
| `iam_root_hardware_mfa_enabled` | **Critical** | Accepted: root uses virtual MFA; the check requires a hardware key |
| `iam_group_administrator_access_policy` (`admin`) | High | Accepted for the same reason as the first one |
| `cloudtrail_multi_region_enabled` | High | Accepted: the trail was deleted when the lab was closed |
| `guardduty_is_enabled`, `securityhub_enabled` | High | Not enabled: paid services after the trial period |
| `iam_role_cross_service_confused_deputy_prevention` (1) | High | Accepted: it is the role of a Lambda function that is being kept |
| `iam_password_policy_expires_passwords_within_90_days_or_less` | Medium | Accepted: with MFA and long passwords, periodic expiry adds little |

### Repository structure

```
├── README.md            # this document
├── img/                 # screenshots with sensitive data redacted
└── informes/            # Prowler reports (excluded from repo: contain account data)
```

### Security / privacy note

- Prowler reports contain the AWS account identifier, so they are **not published** in the repository (`.gitignore`).
- Sensitive data (account ID, email, user IDs) has been covered with opaque black rectangles in all screenshots.
