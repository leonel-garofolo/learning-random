# AWS Cloud Learning Roadmap

Práctica de AWS orientada a un perfil Java/Spring Boot, con LocalStack y Docker en Ubuntu sobre WSL para evitar costes. La cuenta real se usa solo cuando el laboratorio lo indica y con alerta de presupuesto activa.


## Tabla de contenido

- [Entorno local](#entorno-local)
  - [Iniciar LocalStack](#iniciar-localstack)
- [Comandos practicados](#comandos-practicados)
  - [S3: buckets y objetos](#s3-buckets-y-objetos)
  - [SQS: ciclo de vida de mensajes](#sqs-ciclo-de-vida-de-mensajes)
  - [IAM: laboratorio actual](#iam-laboratorio-actual)
  - [Crear y asociar policy de solo lectura](#iam-crear-y-asociar-policy-de-solo-lectura)
  - [Roles y credenciales temporales con STS](#iam-roles-y-credenciales-temporales-con-sts-sesion-completada-18-dic-2026)
  - [Prueba de permisos en AWS real](#iam-prueba-de-permisos-en-aws-real-sesion-completada-18-dic-2026)
- [Conceptos clave](#conceptos-clave)
- [Roadmap](#roadmap)
  - [Laboratorio 2: IAM](#laboratorio-2-iam-plan-aproximadamente-4-horas)
- [Higiene de costes](#higiene-de-costes)

- [Rutas de la consola AWS](#rutas-de-la-consola-aws)

## Entorno local

- Docker Engine corre en WSL Ubuntu.
- LocalStack usa el contenedor `localstack` y expone la API en `http://localhost:4566`.
- Perfil AWS CLI: `local`; credenciales locales de prueba, nunca credenciales reales.
- Alias habitual en Ubuntu: `awsl`.

### Iniciar LocalStack

```bash
docker start localstack
docker ps
```

Si el alias no está disponible en una nueva terminal, usa la CLI explícitamente:

```bash
aws --profile local --endpoint-url http://localhost:4566 --region us-east-1 sts get-caller-identity
```

Para volver a definir el alias en la terminal actual:

```bash
alias awsl='aws --profile local --endpoint-url http://localhost:4566 --region us-east-1'
```

Comprobar que LocalStack responde:

```bash
awsl sts get-caller-identity
```

## Comandos practicados

### S3: buckets y objetos

```bash
awsl s3 mb s3://lab1-bucket
awsl s3 cp hola.txt s3://lab1-bucket/hola.txt
awsl s3 cp hola.txt s3://lab1-bucket/docs/2026/hola.txt
awsl s3 ls s3://lab1-bucket --recursive
```

S3 almacena objetos identificados por claves. Las rutas con `/` parecen carpetas en la consola, pero son parte del nombre de la clave. Los nombres de bucket son globalmente únicos; cada bucket, sin embargo, pertenece a una región.

### SQS: ciclo de vida de mensajes

```bash
awsl sqs create-queue --queue-name lab1-cola
Q='http://sqs.us-east-1.localhost.localstack.cloud:4566/000000000000/lab1-cola'
awsl sqs send-message --queue-url "$Q" --message-body 'pedido-001'
awsl sqs receive-message --queue-url "$Q"
```

Al recibir, el mensaje queda temporalmente invisible (30 segundos por defecto). Para borrarlo hay que usar el `ReceiptHandle` de esa entrega, no el `MessageId`:

```bash
RH=$(awsl sqs receive-message --queue-url "$Q" --query 'Messages[0].ReceiptHandle' --output text)
awsl sqs delete-message --queue-url "$Q" --receipt-handle "$RH"
awsl sqs get-queue-attributes --queue-url "$Q" --attribute-names QueueArn ApproximateNumberOfMessages
```

### IAM: laboratorio actual

Objetivo de la sesión: crear el usuario `dev-leo`, un grupo `lectores`, añadir el usuario al grupo y luego asignar una policy de lectura limitada a `lab1-bucket`.

```bash
awsl iam list-users
awsl iam create-user --user-name dev-leo
awsl iam create-group --group-name lectores
awsl iam add-user-to-group --user-name dev-leo --group-name lectores
```

El alias `awsl` solo vive en la terminal donde se definió. Si no existe, anteponer `aws --profile local --endpoint-url http://localhost:4566 --region us-east-1` al subcomando `iam`.


## Rutas de la consola AWS

Rutas usadas en el laboratorio de IAM con la consola en español. Los nombres pueden variar ligeramente con el idioma o las actualizaciones de la interfaz.

- **Comprobar MFA de root:** menú de cuenta (arriba a la derecha) → **Credenciales de seguridad** → **Autenticación multifactor (MFA)**.
- **Revisar el presupuesto y sus alertas:** **Facturación y administración de costos** → **Presupuestos** → abrir el presupuesto → revisar **Alertas**. La alerta avisa; no impone un límite de gasto.
- **Crear un bucket para la prueba:** **S3** → **Buckets** → **Crear bucket**. Para este laboratorio se eligió Europa (Estocolmo) y se mantuvo el bloqueo de acceso público.
- **Crear una policy administrada:** **IAM** → **Políticas** → **Crear política** → pestaña/editor **JSON** → pegar el documento → **Siguiente** → asignar nombre → crear.
- **Crear usuario de prueba:** **IAM** → **Usuarios** → **Crear usuario**. Se dejó desactivado el acceso a la consola.
- **Adjuntar policy al usuario:** abrir el usuario → **Permisos** → **Agregar permisos** → **Adjuntar políticas directamente** → buscar y seleccionar la policy. No elegir "Agregar persona al grupo" para el usuario aislado de esta prueba.
- **Crear clave de acceso:** abrir el usuario → **Credenciales de seguridad** → **Claves de acceso** → **Crear clave de acceso** → caso de uso **CLI**. Guardar el secreto localmente; AWS lo muestra una sola vez.
- **Limpieza:** en el usuario, borrar la clave de acceso y luego el usuario; en **S3 → Buckets**, vaciar y eliminar el bucket de laboratorio.
## Conceptos clave

- **ARN (Amazon Resource Name):** identificador con forma `arn:partition:service:region:account:resource`. Ejemplo SQS local: `arn:aws:sqs:us-east-1:000000000000:lab1-cola`. `000000000000` es la cuenta simulada de LocalStack.
- **IAM policy:** documento JSON que concede o deniega acciones sobre recursos. El ARN del bucket (`arn:aws:s3:::lab1-bucket`) y el de sus objetos (`arn:aws:s3:::lab1-bucket/*`) son recursos distintos.
- **SQS vs Kafka:** SQS es una cola gestionada donde el mensaje se elimina tras procesarlo; Kafka conserva un log según retención y permite replay por grupo consumidor.
- **Regiones:** SQS es regional. No replica automáticamente mensajes a otra región; patrones posibles para estudiar después son SNS fan-out y EventBridge.
- **Seguridad:** en AWS, usar roles y credenciales temporales para cargas de trabajo; evitar claves estáticas. Un Deny explícito prevalece sobre un Allow.

## Roadmap

Esta ruta separa **fundamentos**, **experiencia práctica** y **preparación específica para una certificación**. Los fundamentos son necesarios, pero por sí solos no equivalen a estar preparado para el examen.

1. **Fundamentos AWS:** CLI, S3, SQS, IAM, VPC y EC2. Aprender servicios base, permisos, redes y operación segura.
2. **Kubernetes local:** Pods, Deployments, Services, ConfigMaps/Secrets, Ingress y Helm con kind o minikube.
3. **Proyecto Java desplegado:** aplicación Spring Boot en ECS/Fargate y RDS, con S3/SQS, IAM, VPC, Terraform y CI/CD. Este será el principal resultado práctico para mostrar en el portfolio y conversar en entrevistas.
4. **Serverless:** Lambda, EventBridge y DynamoDB con un bot pequeño.
5. **Preparación y examen AWS Certified Developer – Associate (DVA-C03):** estudiar el blueprint vigente, practicar preguntas y cerrar brechas en desarrollo, seguridad, pruebas/despliegue, troubleshooting y optimización. **Objetivo: obtener al menos una certificación AWS durante 2027**, sujeto al avance y a la preparación para aprobar.
6. **Ampliación opcional:** Solutions Architect Associate para profundizar en diseño de arquitecturas si sigue alineado con los puestos buscados.

### Cómo reflejarlo en el CV mientras estudias

- Antes de aprobar, indícalo como **“AWS Certified Developer – Associate (DVA-C03) — en preparación; objetivo 2027”** solo cuando ya estés siguiendo esa preparación específica. No lo pongas en la sección de certificaciones obtenidas.
- Añade una sección **Formación y desarrollo profesional** para registrar la ruta de AWS y los temas practicados (IAM, S3, SQS, VPC, EC2), con fechas reales.
- Cuando el proyecto Spring Boot esté desplegado, descríbelo en **Proyectos** con tecnologías y decisiones verificables. Para tu perfil, ese trabajo junto con la experiencia profesional da evidencia concreta; no hace falta inventar cursos ni certificaciones.
- Al aprobar, muévelo a **Certificaciones** con el nombre oficial y la fecha.

### Laboratorio 2: IAM (plan, aproximadamente 4 horas)

1. Usuarios, grupos y policy de solo lectura para el bucket en LocalStack.
2. Roles, trust policy y credenciales temporales con STS.
3. Revisión de MFA de root y prueba controlada de permisos en AWS real; eliminar usuario y claves de prueba al terminar.
4. Evaluación de permisos: denegación implícita, Deny explícito y mini examen.

## Higiene de costes

La práctica diaria se hace en LocalStack. Antes de usar AWS real, confirmar que la alerta de presupuesto está activa, revisar región y recursos, y borrar los recursos creados al finalizar. Los recursos y cargos reales pueden tardar en reflejarse en Billing.

#### IAM: crear y asociar policy de solo lectura

En Ubuntu, con `policy-lectura.json` ya creado y `lectura-lab1-bucket` ya registrada en IAM:

```bash
awsl iam add-user-to-group --user-name dev-leo --group-name lectores
awsl iam create-policy --policy-name lectura-lab1-bucket --policy-document file://policy-lectura.json
awsl iam attach-group-policy --group-name lectores --policy-arn arn:aws:iam::000000000000:policy/lectura-lab1-bucket
```

La policy requiere `s3:ListBucket` sobre `arn:aws:s3:::lab1-bucket` y `s3:GetObject` sobre `arn:aws:s3:::lab1-bucket/*`. El bucket y sus objetos son recursos distintos en IAM.

#### IAM: roles y credenciales temporales con STS (sesión completada, 18 dic 2026)

Se creó el rol `lector-lab1` con una trust policy que permite a la cuenta simulada de LocalStack asumirlo. Se adjuntó al rol la policy administrada `lectura-lab1-bucket` y se usó `sts assume-role` para obtener credenciales temporales. La CLI con el perfil temporal confirmó la identidad `assumed-role/lector-lab1/practica-lector` y listó `prueba-iam.txt` en `lab1-bucket`.

El flujo de usuario y grupo es un camino de permisos independiente. Ser miembro de `lectores` no hace que el usuario asuma automáticamente el rol: para `assume-role`, la trust policy del rol debe confiar en la identidad que lo solicita y esa identidad también necesita permiso `sts:AssumeRole` en AWS real.

```mermaid
flowchart LR
    subgraph Usuario_y_grupo[Permisos directos del usuario]
        U[Usuario dev-leo] -->|pertenece a| G[Grupo lectores]
        G -->|tiene adjunta| P[Policy lectura-lab1-bucket]
        P -->|Allow ListBucket y GetObject| B[(Bucket lab1-bucket y sus objetos)]
    end

    subgraph Rol_y_STS[Acceso temporal mediante rol]
        Caller[Identidad que solicita acceso] -->|sts:AssumeRole, si está autorizado| STS[AWS STS]
        T[Trust policy del rol: quién puede asumirlo] -. autoriza .-> STS
        STS -->|credenciales temporales| Session[Sesión asumida: lector-lab1]
        RP[Policy de permisos adjunta al rol] -->|Allow ListBucket y GetObject| Session
        Session -->|acceso permitido| B
    end
```

Para revisar la identidad asumida y probar lectura en LocalStack:

```bash
aws --profile lector-temporal --endpoint-url http://localhost:4566 sts get-caller-identity
aws --profile lector-temporal --endpoint-url http://localhost:4566 s3 ls s3://lab1-bucket
```

Las credenciales devueltas por STS incluyen `AccessKeyId`, `SecretAccessKey`, `SessionToken` y `Expiration`. El token debe configurarse junto con las claves; son temporales y no deben compartirse. El perfil `lector-temporal` es solo para el laboratorio local.

#### IAM: prueba de permisos en AWS real (sesión completada, 18 dic 2026)

Con el usuario temporal `iam-lab-lector` y una policy limitada al bucket `iam-lab-leo-7f3a`, se verificó que `s3 ls` estaba permitido y que `s3 cp` falló con `AccessDenied` para `s3:PutObject`. La prueba terminó y se confirmó la limpieza: clave de acceso y usuario eliminados; bucket de laboratorio vaciado y eliminado. La alerta de presupuesto estaba configurada a 10 USD. Una alerta notifica, pero no limita ni bloquea el gasto.



