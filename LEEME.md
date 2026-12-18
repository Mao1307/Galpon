# Mi Galpón · versión instalable

App para planificar y llevar día a día criaderos de pollos de engorde y gallinas ponedoras en Lima.
Incluye la **Academia avícola** con sus cursos y un resumen de tips. Se instala en el celular, **funciona sin internet**
y **guarda todo en línea** (Supabase) para verlo desde cualquier equipo.

## Qué hay en esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app |
| `academia/ponedoras.html`, `academia/engorde.html`, `academia/jalacunca.html` | Tus cursos, integrados a la app (el de gallos está dentro de `jalacunca.html`, módulos 11 a 15) |
| `academia/tips.html` | Resumen de los cursos: datos curiosos y tips puntuales |
| `supabase-config.js` | Datos de conexión a tu base de datos en línea |
| `manifest.webmanifest`, `icons/` | Nombre e ícono para instalarla |
| `sw.js` | Guarda la app en el celular para usarla sin señal |
| `vendor/` | Generador de PDF y conexión a Supabase (funcionan sin internet) |

---

## 1. Dónde está publicada

La app se publica en **Vercel** desde este repositorio de GitHub. Cada vez que subes un cambio
a la rama `main`, Vercel publica la versión nueva sola en 1–2 minutos.

## 2. Base de datos en línea (Supabase)

Tus proyectos y el avance de los cursos se guardan en **Supabase** (proyecto `mi-galpon`, región São Paulo, plan gratuito).
Los datos de conexión están en `supabase-config.js`. No son una contraseña: es normal que sean visibles.
Lo que protege tus datos son las reglas de la base de datos (RLS): **cada cuenta solo puede ver y cambiar lo suyo**.

Tablas:
| Tabla | Qué guarda |
|---|---|
| `projects` | Un registro por proyecto (lote) de cada cuenta |
| `user_meta` | El avance de los cursos de la Academia |

### Ajuste recomendado (una sola vez)
En **supabase.com → proyecto mi-galpon → Authentication → URL Configuration**, pon en **Site URL**
la dirección de la app en Vercel (por ejemplo `https://galpon.vercel.app`) y agrégala también en **Redirect URLs**.
Así el enlace del correo de confirmación te devuelve a la app.

## 3. Usar la app en varios equipos

1. Abre la app con internet. En **Proyectos** aparece **"Guarda tus datos en línea"**.
2. La primera vez: escribe tu correo y una contraseña → **Crear cuenta**. Abre el correo de confirmación,
   pulsa el enlace, vuelve a la app y pulsa **Entrar**.
3. Tus proyectos del celular se suben solos. Arriba verás **"Guardado en la nube"**.
4. En otro celular o computadora, abre la misma dirección y **Entrar** con el mismo correo y contraseña.
   Los cambios aparecen en los otros equipos casi al instante.

Sin señal dirá **"Sin señal · se sube luego"**: sigue registrando, todo se sube cuando vuelva la conexión.

**Ojo:** cada dirección web guarda sus datos aparte en el celular. Si usabas la app desde GitHub Pages,
ábrela ahí una vez, entra con tu cuenta para que suba tus proyectos, y luego usa la dirección de Vercel.
También puedes pasar los datos con **Descargar respaldo** y **Restaurar respaldo**.

### Cuentas y administración
- **Hay que iniciar sesión para usar la app.** Sin sesión solo se ve la pantalla de ingreso; los cursos y tips tampoco se abren.
  Si ya entraste antes en ese celular, la app abre aunque no haya señal.
- Al **cerrar sesión** se borran los datos guardados en ese equipo (siguen en la nube). Si hay cambios sin subir, la app pide conectarse primero.
- Cualquiera puede crear su cuenta, pero queda **en revisión** hasta que el administrador la apruebe.
  Mientras tanto solo ve el aviso de revisión; al ser aprobada entra a la app.
- El administrador ve en Proyectos la tarjeta **Cuentas de Mi Galpón**: lista de cuentas con fecha de registro,
  último ingreso y número de lotes, y botones para **Aprobar**, **Suspender**, **Reactivar** y **Eliminar**.
- **Suspender** bloquea el ingreso y deja de guardar en la nube; los datos se conservan. **Eliminar** borra la cuenta
  y todos sus datos en la nube (no se puede deshacer).
- El administrador no ve los lotes de los demás: solo cuántos tienen y cuándo registraron por última vez.
- Para nombrar otro administrador hay que hacerlo en Supabase (tabla `profiles`, columna `role` = `admin`).

### Si algo falla
| Mensaje | Qué hacer |
|---|---|
| "Tu cuenta está esperando aprobación" | El administrador debe aprobarla en **Cuentas de Mi Galpón** |
| "Primero confirma tu correo" | Abre el enlace del correo (revisa spam) y pulsa **Entrar** |
| "Correo o contraseña incorrectos" | Revisa los datos o usa **Olvidé mi contraseña** |
| "Demasiados intentos" | El plan gratuito limita los correos por hora; espera unos minutos |
| "No se pudo conectar con la nube" | Revisa que `supabase-config.js` no tenga comillas o comas borradas |

---

## 4. Academia avícola

- En la pantalla de **Proyectos** está la sección **Academia avícola** con tus tres cursos y su avance:
  gallinas ponedoras (9 módulos), pollos de engorde (19 módulos, con bitácora del lote), gallinas jalacunca (10 módulos, con simulador de cruces)
  y gallos jalacunca (5 módulos, del 11 al 15 dentro del curso de jalacunca).
- **Resumen y tips:** datos curiosos y tips puntuales de los 4 cursos, con un tip al azar y enlace a cada módulo.
- Dentro de cada lote, en **Plan** y **Resumen**, hay enlaces directos a los módulos que tocan ese tema
  (producción y sanidad, costos, comercialización, finanzas, calculadora y plan de negocio).
  El curso que se abre depende del lote: ponedoras o engorde. Si el lote tiene jalakunkas, también aparece el curso de jalacunca.
- Para regresar desde un curso, usa **← Mi Galpón** arriba.
- Los cursos funcionan sin internet y su avance (lecciones leídas, quizzes, tareas, calculadora y plan de negocio)
  se guarda en la nube junto con tus proyectos y va dentro del respaldo.

---

## 5. Copia de tus datos
Aunque todo está en la nube, puedes descargar una **copia** (archivo `.json`) con **Descargar copia** en la tarjeta de tu cuenta.
Incluye tus proyectos y el avance de los cursos. Se recupera con **Restaurar copia**.

## 6. Próximas actualizaciones
Antes de subir una versión nueva, cambia en `sw.js` la línea `const VERSION = 'mi-galpon-v9'`
a `v10`, `v11`, etc. **No reemplaces `supabase-config.js`**.

---
Los valores de crecimiento, alimento, postura, vacunas y precios son referenciales (guías de Aviagen,
Cobb-Vantress, Lohmann, Hy-Line e ISA; precios 2026). Confírmalos con tu médico veterinario o zootecnista,
un contador y SENASA. ESAN no participa ni respalda los cursos.
