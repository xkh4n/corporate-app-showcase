# Kit LinkedIn · corporate-app

Todo lo necesario para presentar el proyecto en LinkedIn: piezas gráficas, publicaciones listas
para copiar y textos para el perfil.

## Piezas gráficas

| Archivo | Medida | Dónde va |
|---|---|---|
| [`carrusel.pdf`](carrusel.pdf) | 8 láminas · 1080×1350 | Publicación tipo **documento** (Inicio → Crear publicación → `+` → Documento) |
| [`post-imagen.png`](post-imagen.png) | 1200×627 | Imagen de una publicación, o miniatura en **Destacados** |
| [`banner.png`](banner.png) | 1584×396 | Portada del perfil (el lado izquierdo queda libre para tu foto) |
| [`../docs/dossier.pdf`](../docs/dossier.pdf) | A4 · 9 páginas | Sección **Destacados** o adjunto al postular |

---

## 1 · Publicación de lanzamiento (con el carrusel)

> Título del documento al subir el PDF: **corporate-app · Un ERP construido desde cero**

```
Llevo meses construyendo un ERP corporativo desde cero. Hoy por fin lo muestro.

corporate-app nació de algo que se repite en muchas empresas: las compras van por correo, los activos viven en una planilla que nadie actualiza y soporte no sabe qué equipo tiene cada persona.

Así que armé una plataforma que sigue el ciclo completo:
→ Solicitud, cotización, autorización y orden de compra
→ Recepción y alta del activo con etiqueta
→ Entrega con acta en PDF, soporte ITIL v4 e inventario físico
→ Depreciación mensual y baja contable

Algunos números:
• ~74.000 líneas de TypeScript
• 215 endpoints REST y 90 pantallas en React
• 159 permisos por rol
• 4 bases de datos replicadas y 3 réplicas de la API

Lo que más disfruté fue decidir dónde vive cada dato. Los datos personales y las compras van en SQL Server con Availability Group; permisos y activos en PostgreSQL; el catálogo en MongoDB; sesiones y tiempo real en Redis. Cada uno por lo que necesita, no por costumbre.

El código es privado porque sigue en desarrollo, pero dejé un dossier con la arquitectura y las decisiones técnicas. Link en el primer comentario.

Si trabajas en operaciones, TI o desarrollo, me encantaría saber: ¿qué proceso de tu empresa sigue viviendo en una planilla?

#DesarrolloDeSoftware #TypeScript #NodeJS #React #ArquitecturaDeSoftware #ERP #Docker
```

**Primer comentario** (publícalo apenas salga el post; LinkedIn muestra menos las publicaciones con links en el texto):

```
📄 Dossier completo, arquitectura y stack: https://xkh4n.github.io/corporate-app-showcase/
💻 Vitrina en GitHub: https://github.com/xkh4n/corporate-app-showcase
Si quieres una demo en vivo, escríbeme por mensaje directo.
```

---

## 2 · Serie técnica (una por semana después del lanzamiento)

### Semana 2 · Arquitectura (con `post-imagen.png`)

```
«¿Por qué cuatro bases de datos? ¿No es demasiado?»

Es la pregunta que más me hicieron sobre corporate-app. La respuesta corta: cada dato tiene necesidades distintas.

🔒 Datos personales y compras → SQL Server con Availability Group. Aquí la consistencia fuerte no se negocia.
🧩 Permisos y activos → PostgreSQL con replicación. Relacional puro, integridad estricta.
📦 Catálogo de productos → MongoDB. Un notebook y una silla no tienen los mismos atributos.
⚡ Sesiones, tokens y tiempo real → Redis. Volátil, rápido y compartido entre las 3 réplicas de la API.

Y una regla que no tiene excepciones: ningún motor publica puertos. Todo entra por NGINX con TLS.

¿Más complejidad operativa? Sí. Por eso todo corre en Docker Compose con observabilidad desde el primer día: Prometheus, Loki y Grafana.

¿Tú cómo eliges el motor de base de datos en tus proyectos?

#ArquitecturaDeSoftware #BasesDeDatos #PostgreSQL #SQLServer #MongoDB #Redis
```

### Semana 3 · Un bug real

```
El bug más interesante que encontré este año no lo detectó ningún test.

En corporate-app la API corre en 3 réplicas. La primera vez que levanté un ambiente nuevo, las tres intentaron migrar la base de datos al mismo tiempo… y chocaron entre sí.

Solo aparece en un arranque en frío, con las tres réplicas compitiendo contra una base recién creada.

La solución:
1. Migraciones idempotentes: ejecutarlas dos veces da el mismo resultado.
2. Un bloqueo de migración: solo una réplica migra; las demás esperan.
3. Reinicio automático de los contenedores como red de seguridad.

Hoy un ambiente nuevo converge solo, sin que nadie toque nada.

La lección: si tu sistema va a correr con varias instancias, pruébalo con varias instancias desde el principio.

#DevOps #Docker #NodeJS #Backend #Aprendizaje
```

### Semana 4 · Seguridad como proceso

```
En corporate-app nadie puede hacer push a producción sin una revisión de seguridad vigente para ese commit exacto. Ni siquiera yo.

Un hook de git lo bloquea. Y antes de llegar ahí, el código pasa por:
develop → testing → una rama intermedia limpia → revisión de seguridad → master

Una guardia de CI impide además que tests o configuración de prueba lleguen a producción.

¿Es más lento? Un poco. Pero también valido cada ambiente en vivo, con peticiones reales contra TLS. Así apareció un header HSTS que NGINX nunca le enviaba al navegador, algo que ni nginx -t ni un linter detectan.

La seguridad funciona mejor como un paso del proceso que como una revisión al final.

#Ciberseguridad #DevSecOps #DesarrolloDeSoftware #NGINX #GitHub
```

### Semana 5 · Producto (con una captura de la toma de inventario)

```
Hacer inventario físico de equipos solía ser una planilla, un lápiz y una semana de diferencias que nadie cuadraba.

En corporate-app el auditor:
1. Abre una toma de inventario
2. Lee cada equipo con un lector de códigos USB o Bluetooth (o escribe la serie)
3. La cierra

El sistema hace el resto: actualiza dónde está cada activo y quién lo tiene, crea los que no existían con una etiqueta nueva, lista los que faltan y entrega un informe en PDF.

Lo que más me gusta es que el Kardex de valorización no se rompe en el proceso.

¿Cómo hacen inventario de activos en tu empresa?

#GestionDeActivos #ERP #TransformacionDigital #ProductDesign
```

---

## 3 · Perfil

### Titular (máx. 220 caracteres)

```
Desarrollador Full Stack · Arquitectura backend y sistemas empresariales · TypeScript, Node.js, React, SQL Server, PostgreSQL, Docker · Creador de corporate-app (ERP)
```

### Acerca de (párrafo para agregar)

```
Hoy dedico gran parte de mi tiempo a corporate-app, un ERP corporativo que diseñé y construí desde cero: compras de punta a punta, gestión y contabilidad de activos, Service Desk ITIL v4 y personas. Corre como microservicios en Docker, con 4 motores de base de datos replicados, 3 réplicas de la API, seguridad integrada al flujo de trabajo y observabilidad con Prometheus y Grafana.

Me interesa construir software que la gente use todos los días y que no se caiga cuando más se necesita.
```

### Sección «Proyectos»

- **Nombre:** corporate-app · ERP corporativo
- **Fecha:** desde 2026 (en curso)
- **URL del proyecto:** `https://xkh4n.github.io/corporate-app-showcase/`
- **Descripción:**

```
ERP corporativo construido desde cero, en desarrollo activo y con funcionalidades en operación.

• Compras: solicitud, cotización, autorización, orden de compra y recepción, con máquina de estados y folios que nunca se reutilizan.
• Activos: Kardex con costo promedio móvil, etiquetas ZPL, actas de entrega en PDF, toma de inventario por TAG, depreciación y baja contable.
• Service Desk ITIL v4: incidentes, problemas, cambios con CAB, base de conocimiento y SLA en horario hábil.
• Seguridad: RBAC con 159 permisos, MFA, sesión + JWT, revisión de seguridad obligatoria antes de producción.
• Arquitectura: 5 stacks Docker, SQL Server AG, PostgreSQL, MongoDB y Redis replicados, 3 réplicas de API tras NGINX con TLS.

~74.000 líneas de TypeScript · 215 endpoints · 90 pantallas React.
```

- **Aptitudes:** TypeScript · Node.js · Express.js · React · SQL Server · PostgreSQL · MongoDB · Redis · Docker · NGINX · Arquitectura de software · ITIL

### Sección «Destacados»

1. **Enlace** → `https://xkh4n.github.io/corporate-app-showcase/` · título «corporate-app · Dossier del proyecto» · miniatura `post-imagen.png`.
2. **Publicación** → el post de lanzamiento con el carrusel.
3. **Medio (PDF)** → `docs/dossier.pdf`.

---

## 4 · Recomendaciones para publicar

- **Horario:** martes a jueves, entre 8:00 y 10:00 (hora de Chile).
- **Primera hora:** responde todos los comentarios; es cuando LinkedIn decide cuánto mostrar el post.
- **Links:** siempre en el primer comentario, no en el texto.
- **Hashtags:** 3 a 7 por publicación.
- **Capturas:** solo con datos de prueba. Ningún nombre, RUT, sueldo, correo ni logo de la empresa donde trabajas sin autorización.
- **Contexto laboral:** si el ERP se usa en tu empleo actual, confirma que puedes mostrarlo públicamente antes de publicar.
