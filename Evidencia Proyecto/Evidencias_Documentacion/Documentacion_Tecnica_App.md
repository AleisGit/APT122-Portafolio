> Copia del README del repositorio de la aplicación (github.com/AleisGit/buk-learning, privado), commit `c825aca`, del 02-12-2026.
> Se omitió la contraseña de las cuentas de prueba.

# Buk Learning

DSS de siniestralidad de la cartera de seguros intermediada por Buk. Proyecto
APT122, Duoc UC, grupo 3: Guillermo Mora, José Montesino y Pablo Pinto.

```
Navegador ──► Next.js (frontend/) ──► API FastAPI (backend/) ──► PostgreSQL 17
              páginas, acciones del      /api/v1, JWT, reglas       la base calcula
              servidor, sesión NextAuth  y permisos                 la siniestralidad
```

El navegador nunca habla con la API: el servidor de Next.js la llama con el
token de la sesión, que viaja cifrado en una cookie `httpOnly`.

## Arquitectura

**`backend/`**: FastAPI, SQLAlchemy 2, Alembic y PostgreSQL. Se organiza por
dominio, y cada módulo tiene sus modelos, esquemas, servicio y rutas:

| Módulo | Qué hace |
|---|---|
| `app/auth` | Login (OAuth2 con contraseña), sesión, recuperación de acceso, roles y permisos |
| `app/miembros` | Personas con acceso: invitar, editar, desactivar, quitar y enlaces de un solo uso |
| `app/empresas` | Empresas cliente (con RUT validado) y su equipo, para administrarlas |
| `app/polizas` | Pólizas y la prima y los siniestros de cada trimestre; exportación a CSV |
| `app/cargas` | Carga de datos desde Excel: plantilla, revisión sin guardar, confirmación de todo junto e historial |
| `app/cartera` | Lectura de la cartera de cada empresa: indicadores, series, niveles de riesgo, búsqueda y orden |
| `app/prediccion` | Etapas 3 y 4: variables al corte, entrenamiento con prueba fuera de tiempo, explicaciones y tablero de decisión |
| `app/conciliacion` | Carga del reporte de cada aseguradora (Excel o CSV) y comparación póliza por póliza con el cálculo propio |
| `app/notificaciones` | Avisos de soporte a las personas de una empresa: la campana, leerlas y borrarlas, y quién ya las leyó |
| `app/seguimiento` | Antes de cada renovación: alertas con «si sigue así», plan de acción con tareas y registro de cómo terminó |
| `app/auditoria` | Registro de accesos: sesiones, consultas y cambios, con quién, cuándo y sobre qué |
| `app/configuracion` | Parámetros que se ajustan desde la aplicación, como la capacidad de revisión |
| `app/catalogos` | Listas y parámetros que usan los formularios (ramos, regiones, umbral, trimestres) |
| `app/sinteticos.py` | Generador de la cartera sintética (ver más abajo) |
| `app/core` | Configuración, base de datos, seguridad, errores y correo |

- **Capas:** las rutas solo traducen HTTP. Las reglas viven en los servicios, que
  lanzan errores propios (`NoEncontrado`, `Conflicto`, `ReglaIncumplida`…). Un
  manejador único los responde siempre con la misma forma:
  `{codigo, mensaje, campos}`.
- **La siniestralidad la calcula la base**, en una columna generada (siniestros ÷
  prima). Los agregados por póliza, empresa y cartera están en
  `app/cartera/calculos.py`, como funciones puras y con pruebas.
- **Migraciones:** el esquema se crea con Alembic, no con `create_all`.
  `alembic check` confirma que los modelos y la base coinciden.

**`frontend/`**: Next.js 16 (App Router, Cache Components), TypeScript,
Tailwind 4, Plotly y NextAuth v5. Conserva el diseño del prototipo.

- **Capa de acceso a datos:** las pantallas leen solo a través de
  `src/lib/dal.ts`. Cada lectura va a la API con el token de la sesión, y la API
  filtra según el rol.
- **Tipos generados:** salen del OpenAPI de la API con `npm run api:tipos`. Si
  la API cambia, TypeScript avisa dónde hay que ajustar el frontend.
- **Cache Components:** el marco de cada pantalla se prerenderiza y los datos
  llegan dentro de un límite de carga (`loading.tsx` o `<Suspense>`).
- **Escritura:** las acciones del servidor llaman a la API y devuelven los
  errores de cada campo al formulario.

## Roles y miembros

Las personas con acceso se llaman **miembros**, no "usuarios" ni
"colaboradores". En Buk, "colaboradores" son los trabajadores de la empresa
cliente, es decir, los asegurados, y usar esa palabra se prestaría a confusión.

| Permiso | Soporte | Administrador de empresa | Asistente de empresa |
|---|:-:|:-:|:-:|
| Ver los datos de las empresas | todas | la suya | la suya |
| Registrar y eliminar empresas | ✓ | | |
| Editar los datos de la empresa | ✓ | ✓ | |
| Ver el resumen, los gráficos y las pólizas | todas | la suya | la suya |
| Agregar y editar pólizas y montos | ✓ | ✓ | ✓ |
| Eliminar pólizas | ✓ | ✓ | |
| Ver y gestionar miembros | todos | los de su empresa | |
| Gestionar las cuentas de soporte | ✓ | | |
| Ver el riesgo de renovación y el tablero de decisión | toda la cartera | la suya | la suya |
| Registrar qué se hará con cada póliza y su avance | toda la cartera | la suya | |
| Entrenar el modelo y ver los experimentos | ✓ | | |
| Cargar los reportes de las aseguradoras | ✓ | | |
| Ver el registro de accesos | todo | el de su empresa | |
| Ajustar la capacidad de revisión | ✓ | | |
| Enviar notificaciones a las empresas | ✓ | | |
| Armar el plan de acción y repartir sus tareas | toda la cartera | la suya | |
| Marcar tareas del plan como hechas | toda la cartera | la suya | la suya |
| Registrar cómo terminó una renovación | ✓ | | |

- **Cada rol, sus pantallas:** soporte tiene todos los permisos, pero sus
  pantallas son de administración. Entra a *Empresas cliente*, y en la ficha de
  cada empresa mantiene sus datos, su equipo y sus pólizas, sin gráficos. Para
  ver los gráficos abre *Vista empresa*, que muestra la empresa como la ven sus
  usuarios. Los roles de empresa entran al resumen de su cartera, y en *Mi
  empresa* ven el detalle de cada póliza.
- **Cada rol, su color:** soporte trabaja en una consola con la barra lateral
  oscura y acento verde azulado, con la insignia *Modo soporte*; los roles de
  empresa, con la barra clara y acento índigo, y el nombre de su empresa arriba.
  El tema se aplica antes de pintar la página (sin parpadeo) y las pantallas de
  acceso no cambian. Los colores de riesgo son los mismos para todos.
- **Una sola fuente:** la matriz vive en `backend/app/auth/permisos.py`. Los
  servicios preguntan por permisos, nunca por roles.
- **Alcance por empresa:** lo de otra empresa responde 404, como si no existiera.
- **Invitar a un miembro** crea su cuenta sin contraseña y entrega un enlace de un
  solo uso (vence en 72 horas) para que la defina. A una empresa nueva, soporte
  le invita primero a su administrador desde la ficha, y él agrega las pólizas y
  al resto del equipo. Mientras no hay servidor de correo, quien invita copia el
  enlace desde la pantalla y la API escribe el correo en su registro.
- **Reglas de las cuentas:** nadie cambia su propio rol, empresa ni acceso, ni
  borra su propia cuenta. Siempre queda al menos una cuenta de soporte.

## Carga de datos desde Excel

Registrar la cartera póliza por póliza no escala: una empresa con veinte pólizas
son ochenta pares de montos. *Cargar datos* (`/cargas`) la carga desde la
plantilla de Excel, en un proceso que no guarda nada hasta el final:

1. **Plantilla.** La arma la API según el rol (`GET /cargas/plantilla`): una hoja
   de instrucciones, las hojas de datos con listas desplegables, validación de
   números y fechas y un comentario en cada título, y la hoja de listas. Soporte
   recibe *Empresas*, *Pólizas* y *Reporte aseguradora*; un rol de empresa, solo
   *Pólizas*. Con `?ejemplo=true` viene llena: a soporte le registra una empresa
   con tres pólizas y su reporte (sobre la semilla, la cartera pasa de 70,0 % a
   80,0 %); a un rol de empresa, dos pólizas de la suya.
2. **Revisión.** Se sube el archivo (`POST /cargas`, `.xlsx` o CSV, hasta 2 MB y
   2.000 filas por hoja). Cada hoja se reconoce por su nombre o por sus títulos
   (sin importar mayúsculas ni tildes) y cada fila se valida contra la base con
   las reglas de los formularios. Queda guardada una revisión: lo que se crearía
   y lo que se actualizaría, los **problemas** con su hoja, fila y columna (impiden
   confirmar), los **avisos** (no lo impiden, como una póliza que parece repetida)
   y el **efecto en la cartera**, calculado en memoria. Las secuencias no se tocan.
3. **Confirmación.** `POST /cargas/{id}/aplicar` vuelve a validar lo leído contra
   la base de ese momento, que pudo cambiar, y aplica todo en una sola
   transacción: entra todo o nada. Las empresas y pólizas nuevas reciben su
   código, el efecto se vuelve a leer de la base y cada empresa afectada lo ve en
   su registro de accesos. También se puede descartar.

Reglas que conviene saber:

- **Pólizas:** una nueva lleva los cuatro trimestres del análisis; columnas de
  trimestres anteriores entran como historia. En la columna *Póliza*, un número
  registrado (POL-1001) corrige esa póliza y una celda vacía deja el valor que
  tenía; otro texto es una referencia propia, para nombrarla en la hoja *Reporte
  aseguradora*.
- **Alcance:** un rol de empresa carga solo lo de su empresa (el RUT puede ir
  vacío), solo soporte registra empresas y carga el reporte de la aseguradora.
  Una carga de otra empresa responde como si no existiera.
- **Archivos:** `openpyxl` en modo de solo lectura, con `defusedxml`, y un tope
  de tamaño descomprimido contra archivos armados para agotar la memoria. Un
  `.xls` antiguo se rechaza con la indicación de guardarlo como `.xlsx`.

## Notificaciones

Soporte les avisa algo a las personas de una empresa y cada una lo ve en la
campana de la barra superior, con el número de las que no ha leído.

1. **Enviar** (`/notificaciones/nueva`): desde la ficha de una empresa
   (*Enviar notificación*) o de una póliza (*Avisar a la empresa*). Soporte
   elige a quién de su equipo, escribe el asunto y el mensaje y, si quiere, a
   qué pantalla lleva el aviso: el resumen, las pólizas, el tablero de
   decisión, el riesgo, la conciliación o una de sus pólizas.
2. **Recibir:** la campana se pone al día sola cada 30 segundos y al volver a
   la pestaña. Al abrir un aviso queda leído y lleva a su pantalla. En
   `/notificaciones` están todos, para marcarlos como leídos o borrarlos.
3. **Seguimiento:** soporte ve en `/notificaciones` lo que envió, una fila por
   persona, con la fecha en que cada una lo leyó.

Reglas que conviene saber:

- **Quién:** enviar pide el permiso `notificaciones:enviar`, que solo tiene
  soporte. Los destinatarios tienen que ser personas activas de esa empresa.
  Leer, marcar y borrar no piden permiso: cada persona maneja solo las suyas, y
  las de otra responden como si no existieran.
- **Enlaces:** el aviso nunca guarda una dirección escrita a mano: la arma la
  API a partir de una pantalla de la lista o de una póliza de la empresa, y la
  base solo acepta rutas internas.
- **Registro:** cada envío queda en el registro de accesos de la empresa, con a
  quién se le envió.

## Seguimiento antes de la renovación

El camino de trabajo que se ve en el menú: avisar a tiempo, simular, armar un
plan y registrar cómo terminó la renovación. Lo técnico (el modelo, la
conciliación, los permisos) queda en el grupo *Más herramientas*, cerrado.

1. **Alertas** (`/alertas`, soporte): las pólizas sobre el 50 % (o 60 % o 70 %)
   que siguen subiendo, más las que pasarían el umbral antes de renovar. Cada
   una con «si sigue así»: la recta de mínimos cuadrados de sus trimestres del
   año, proyectada desde el último trimestre real hasta el de su renovación
   (`app/seguimiento/tendencia.py`). *Avisar* abre el formulario de
   notificaciones con el mensaje ya escrito con sus cifras
   (`GET /alertas/{numero}/mensaje`) y lleva al simulador de la póliza. La fila
   muestra el último aviso y cuántos lo leyeron (las notificaciones guardan la
   póliza de la que hablan). Las que ya renovaron salen de la lista.
2. **Simulador** (`/simulador`): parte de «si sigue así» al renovar y, con una
   barra, prueba cuánto bajar los siniestros: la siniestralidad baja en la misma
   proporción, porque es siniestros ÷ prima. Muestra el alza que pediría la
   aseguradora (la que devuelve la póliza al umbral) y si Buk conserva su
   comisión. La cuenta la hace el navegador; *Crear plan de acción con esta
   meta* la guarda.
3. **Plan de acción** (`/planes` y `/planes/{numero}`): la meta y las tareas, con
   responsable (alguien de la empresa o de soporte) y fecha, más tareas típicas
   del ramo para agregar con un clic. Hay un plan por póliza y renovación.
4. **Renovaciones** (`/renovaciones`): soporte registra el resultado (renovada,
   con alza o no renovada) desde el plan; eso cierra el plan. La pantalla mide
   lo que importa: cuántas se renovaron, cuánta comisión se conservó, si las que
   tuvieron plan se renuevan más, y las que renuevan en los próximos 90 días.

La aplicación avisa sola al otro lado, por la misma campana: a soporte cuando una
empresa arma un plan; a quien le asignan una tarea; a quien armó el plan cuando
alguien termina una; y a la empresa cuando se registra su renovación. Soporte ve
esos avisos en la pestaña *Recibidas* de `/notificaciones`. Todo queda en el
registro de accesos de la empresa.

Reglas que conviene saber:

- **Permisos:** armar el plan y repartir tareas, `planes:gestionar` (soporte y
  quien administra la empresa); marcar una tarea, cualquiera que vea la póliza;
  registrar la renovación, `renovaciones:registrar` (soporte).
- **Ciclo:** una renovación es «de este ciclo» si su fecha es posterior al cierre
  del período. Quitar el registro reabre el plan.
- **La ficha de la póliza** trae «si sigue así» y sus accesos al simulador y al
  plan; la estimación del modelo queda plegada debajo.

## Modelo predictivo y tablero de decisión

**Qué predice.** Para cada póliza, la probabilidad de que su siniestralidad del
trimestre siguiente llegue al umbral técnico (75 %). La unidad es la póliza en
un trimestre, nunca el asegurado.

- **Variables al corte:** solo lo que se sabía al cierre del trimestre t: la
  siniestralidad de t y de t − 1, la de los últimos 12 meses, el cambio en el año
  y contra el trimestre anterior, la variabilidad, cuántos trimestres estuvo
  sobre el umbral, la prima, los asegurados, la comisión, la antigüedad y el
  ramo. Quedan fuera, porque filtrarían el futuro, los montos de t + 1, la prima
  reajustada y el estado final de la renovación (`app/prediccion/variables.py`).
- **Prueba fuera de tiempo:** se entrena con los trimestres más antiguos y se
  prueba con los tres más recientes, que el modelo no vio. Hacen falta al menos
  nueve trimestres seguidos de historia.
- **Candidatos:** la regla actual (persistencia: lo más alto hoy, primero) como
  línea base, una regresión logística y un árbol de decisión de profundidad 4.
  Los dos son interpretables.
- **Métrica que decide:** precision@k, donde k es la capacidad de revisión del
  equipo (10 pólizas por período, ajustable en *Configuración*): de las k que se
  priorizan, cuántas superaron el umbral. También se informan recall@k, PR-AUC,
  ROC-AUC y la comisión anticipada. El modelo sirve solo si supera a la
  persistencia en la prueba.
- **Probabilidades:** las clases se ponderan por el desbalance al entrenar y
  luego las probabilidades se devuelven a la tasa real.
- **Explicaciones:** cada póliza trae lo que más sube y lo que más baja su
  riesgo. En la regresión es el coeficiente por el valor estandarizado (en un
  modelo lineal coincide con SHAP); en el árbol, lo que cambia la probabilidad en
  cada división de su camino. Las columnas del ramo se suman en un solo factor.

**Dónde se ve.** *Experimentos* (soporte) entrena con la cartera actual y
compara los candidatos; cada entrenamiento queda guardado con sus métricas y el
último exitoso es el que se usa. *Riesgo de renovación* tiene todas las pólizas
con filtros, y la ficha de cada póliza, su predicción.

**Tablero de decisión.** Arriba explica en tres pasos cómo se usa. Abajo está la
lista de trabajo: las k pólizas que el equipo alcanza a revisar, de la más
urgente a la menos. De cada una muestra lo que más pesa en su riesgo, su
siniestralidad de hoy, cuándo renueva y la comisión en juego (comisión anual ×
probabilidad). También trae una **acción sugerida** y lo que el equipo decidió
hacer con ella.

- **Acción sugerida:** sale de reglas simples, en este orden:
  - Con probabilidad baja, no requiere acción (o se sigue de cerca, si hoy está
    sobre el umbral).
  - Si renueva en 90 días o menos, se prepara la renovación, o se cotiza con
    otras aseguradoras si los siniestros ya superan la prima.
  - Si hay tiempo, un plan de prevención.
  - Si podría bajar sola, se sigue de cerca.
- **Decisión:** quien administra (soporte o el administrador de la empresa)
  elige la acción, su avance (por hacer, en curso o hecha) y una nota. Vale para
  el trimestre que se predice y guarda la probabilidad que tenía la póliza al
  decidir, para evaluar después si la acción sirvió. Cada cambio queda en el
  registro de accesos. Una póliza fuera de las k con una decisión se suma a la
  lista. El asistente ve el avance, pero no decide.

El tablero también marca las **alertas tempranas**: pólizas priorizadas con
probabilidad media o alta aunque hoy estén bajo el umbral, que la regla actual no
vería. El tablero ordena, explica y sugiere; la decisión es del equipo.

**Datos sintéticos.** La semilla tiene pocos trimestres, y la cartera real de
Buk no está en el proyecto. Para entrenar y mostrar el método,
`python -m app.sinteticos` agrega una cartera sintética de 80 empresas con 12
trimestres cada una, con la misma estructura que la real, y los reportes de las
aseguradoras para la conciliación. Se carga una sola vez y la fecha queda
registrada (soporte la ve en *Configuración*). Las métricas del modelo miden el
método sobre esos datos, no su desempeño sobre la cartera real.

## Cómo levantarlo

Requiere Docker, Python 3.12 o superior y Node.js 20.9 o superior.

```bash
# 1. base de datos (PostgreSQL 17 en el puerto 55432)
docker compose up -d db

# 2. API
cd backend
python -m venv .venv
.venv\Scripts\activate              # Windows (en macOS / Linux: source .venv/bin/activate)
pip install -r requirements-dev.txt
copy .env.example .env              # y cambiar JWT_SECRETO
alembic upgrade head
python -m app.semilla               # datos iniciales: solo si la base está vacía
python -m app.sinteticos --entrenar # opcional: cartera sintética y primer modelo
uvicorn app.main:app --port 8000    # documentación en http://localhost:8000/docs

# 3. interfaz
cd frontend
npm install
copy .env.example .env.local        # y poner un AUTH_SECRET aleatorio
npm run dev                         # http://localhost:3000
```

En Windows con Python 3.14, `uvicorn --reload` a veces deja escuchando el
proceso anterior y los cambios no se ven: en ese caso, reinicia la API.

**Cuentas de la semilla.** Todas usan la contraseña que fija `SEMILLA_CLAVE` en el
`.env` de la API:

| Correo | Rol |
|---|---|
| soporte@buklearning.cl | Soporte |
| maria.rojas@transportesandes.cl | Administrador de empresa, Transportes Andes SpA |
| diego.fuentes@transportesandes.cl | Asistente de empresa, Transportes Andes SpA |
| carla.munoz@alimentosdelsur.cl | Administrador de empresa, Alimentos del Sur Ltda. |

Los montos de la semilla son redondos para comprobar cada cálculo a mano: la
cartera parte en 70,0 %.

## Despliegue

`despliegue/` tiene todo lo necesario para correr la aplicación en una sola
máquina con Docker: la base, la API, la interfaz y Caddy, que se encarga del
HTTPS. Hacia afuera solo quedan abiertos los puertos 80 y 443. Sin dominio
propio, sirve la IP pública con sslip.io (por ejemplo, `54-221-120-171.sslip.io`).

```bash
cd despliegue
cp .env.example .env        # dominio, secretos aleatorios y contraseña inicial
docker compose up -d --build
```

Al arrancar, la API aplica las migraciones y carga los datos iniciales si la
base está vacía. Con `DATOS_SINTETICOS=si` (el valor del ejemplo) agrega además
la cartera sintética y, si no hay un modelo, lo entrena. Las dos cosas se hacen
una sola vez: reiniciar no duplica datos ni vuelve a entrenar.

## Pruebas

```bash
cd backend && pytest        # API contra PostgreSQL de verdad (base buk_learning_test)
cd frontend && npm run e2e  # punta a punta en Microsoft Edge, con la API y la interfaz corriendo
```

- **Pruebas de la API:** crean y migran su propia base. Cada prueba corre en una
  transacción que se deshace al terminar.
- **Pruebas de punta a punta:** recorren el flujo completo, con cada rol en lo
  suyo. Soporte registra una empresa e invita a su administradora, que crea su
  contraseña, agrega una póliza y la corrige. Soporte ve la empresa como sus
  usuarios y corrige la póliza desde su ficha. La administradora invita a una
  asistente, que solo ve su empresa, y al cambiarle el rol se cierra su sesión.
  Al final la administradora elimina la póliza y soporte, la empresa. En el
  camino comprueban el color de cada rol, el riesgo de renovación en la ficha de
  la póliza, el período del resumen (trimestre, año e histórico) y el tablero de
  decisión de soporte, de toda la cartera y de una empresa. La administradora
  decide qué hacer con su póliza, marca su avance desde la ficha y la asistente
  ve la decisión sin poder cambiarla. Soporte baja el ejemplo de la carga de
  datos, lo sube, lo revisa y lo confirma, y un archivo con problemas no se deja
  confirmar. Soporte le envía una notificación solo a la administradora de
  Transportes Andes, que la abre desde la campana; soporte ve que la leyó y un
  rol de empresa no puede enviar. Y el seguimiento completo de POL-1001: soporte
  la ve en Alertas y avisa con el mensaje ya escrito; la administradora abre el
  aviso, que la lleva al simulador, prueba bajar los siniestros 10 % y lo guarda
  como plan; le asigna una tarea al asistente, que la marca hecha desde su
  campana, y soporte registra la renovación. Cada corrida crea sus datos y los
  borra. La de la carga supone que la empresa del ejemplo (RUT 78.345.678-8) no
  está registrada, y la del seguimiento, que POL-1001 no tiene plan ni
  renovación registrada (si los tiene, no los toca y se detiene).
- **Pruebas del seguimiento:** la proyección de «si sigue así» (también con un
  trimestre sin datos), las alertas y el aviso escrito con sus cifras, el plan y
  sus tareas con los avisos que generan, quién puede hacer qué y el registro de
  renovaciones con sus indicadores.
- **Pruebas del modelo:** las variables no usan nada posterior al corte, la
  separación es temporal, el modelo supera a la persistencia con la cartera
  sintética y cada rol ve solo sus predicciones. Las de las decisiones cubren
  las reglas de la sugerencia, registrar, cambiar y quitar una decisión, quién
  puede decidir y sobre qué pólizas.
- **Revisión de estilo:** `npm run lint`, `npm run typecheck` y, en el backend,
  `ruff check .`.

## Seguridad

- **Contraseñas:** Argon2id. Al menos 8 caracteres, con letras y números.
- **Tokens:** JWT firmados que duran 8 horas. Cambiar el rol, la empresa, el
  acceso o la contraseña invalida los tokens emitidos antes.
- **Intentos fallidos:** cinco seguidos bloquean el login durante 15 minutos.
- **Respuestas que no revelan cuentas:** el login responde igual exista o no la
  cuenta, y la recuperación de acceso también.
- **Enlaces de contraseña:** son de un solo uso y solo se guarda su huella
  SHA-256. Vencen en 72 horas (invitación) o en 30 minutos (recuperación).
- **Autorización en la API:** se revisan el permiso y el alcance en cada
  petición. La interfaz solo decide qué mostrar.
- **Sesión del frontend:** la cookie va cifrada (NextAuth). La ruta `/api/auth`
  no se monta, así que la sesión no se puede leer desde el navegador.
- **Exportación a CSV:** un texto que empieza con `=`, `+`, `-` o `@` se
  antepone con un apóstrofo, para que Excel no lo ejecute como fórmula.
- **Registro de accesos:** quedan registrados los inicios de sesión (también
  los fallidos y los bloqueos), los cambios de contraseña, las consultas de
  cartera, pólizas, riesgo y conciliación, las exportaciones, los cambios de
  empresas, pólizas y miembros, los entrenamientos, las cargas de reportes y
  los cambios de configuración.
  Soporte ve todo; el administrador de una empresa, solo lo de la suya.
- **Carga de reportes:** solo CSV, hasta 1 MB desde la interfaz (2 MB en la
  API). Una fila con una póliza que no existe o un monto inválido no se carga y
  se informa con su número de fila.

## Decisiones que conviene conocer

- **Plotly**, como dice el documento de la Fase 1. El prototipo usaba Recharts.
  Las tendencias chicas de los indicadores son SVG propio, para no cargar
  Plotly por cuatro puntos.
- **Next.js conserva ocultas las páginas visitadas** (para volver atrás sin
  perder el estado). Por eso cada formulario genera ids únicos con `useId`, y
  las pruebas buscan los campos visibles por su nombre.
- **El trimestre de corte es fijo** (`FECHA_CORTE`, 30-09-2026), para que los
  plazos no cambien entre visitas. La ventana del análisis son los cuatro
  trimestres cerrados hasta ahí, y el modelo predice el siguiente (4T 2026).
- **El modelo se guarda en la base**, serializado junto con su experimento, y la
  API lo carga una vez por proceso. Así cada predicción sale del mismo modelo
  que muestran las métricas.
