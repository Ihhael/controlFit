# 02 · Diseño de mi proyecto (RA2)

> **Plantilla.** Se entrega con **H2, el 21-ene-2027**. La rellenas en dos semanas: apartados **1 a 4** y el **contexto** del 8 (26-nov a 3-dic), y el resto (3 a 10-dic).
> Cómo se hace: guía **H2-A** del repositorio del curso. Borra los bloques «Guía» al rellenar.
> Tu repositorio es público: no escribas claves ni datos personales.

## 1. Información recopilada (CE 2a)

| Tema | Qué he averiguado | Enlace | Fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| Autenticación | Spring Security se engancha a la aplicación con un filtro del contenedor de servlets: revisa todas las peticiones antes de que lleguen a mi código. | https://docs.spring.io/spring-security/reference/servlet/index.html | 2026-12-08 | leído |
| Autenticación | Para el login: permitir un nombre de usuario propio distinto del email (verificándolo), exigir longitud mínima (15 sin doble factor, 8 con él; máximo 64) y filtrar contra contraseñas ya filtradas, sin reglas de mayúsculas ni símbolos. El hash se compara con una función de tiempo constante. | https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html | 2026-12-08 | leído |
| Autenticación | Las contraseñas no se guardan en texto plano: hash lento y fuerte (Argon2id con 19 MiB y 2 iteraciones; si no está, bcrypt con factor 10 o más y límite de 72 bytes) y una sal única por contraseña. SHA-256 no vale para contraseñas. | https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html | 2026-12-08 | leído |
| Accesibilidad | Las WCAG 2.2 se agrupan en cuatro principios con criterios comprobables. Los que afectan a mi interfaz: 1.4.12 espaciado del texto (AA), 2.4.7 foco visible (AA), 3.1.1 idioma declarado en el HTML (A) y 4.1.3 avisos de estado anunciados (AA). | https://www.w3.org/WAI/WCAG22/quickref/ | 2026-12-08 | leído |
| Accesibilidad | En HTML la accesibilidad empieza por usar el elemento correcto para cada cosa. Cada campo del formulario lleva su etiqueta asociada a su `id`, y el orden del código fuente marca el orden de tabulación con el teclado. | https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML | 2026-12-08 | leído |

## 2. Viabilidad técnica (CE 2b)

| Criterio | Alternativa A: MySQL 8 | Alternativa B: SQLite |
|---|---|---|
| ¿La sé usar o la veo en el ciclo? | Sí: la he usado en el módulo de bases de datos. | Sí, en alguna práctica, pero menos. |
| Coste | 0 € en su edición gratuita (licencia exacta sin comprobar). Hay que levantar un servicio con su usuario y su contraseña. | 0 €: el código es de dominio público ([sqlite.org/copyright.html](https://www.sqlite.org/copyright.html), 2026-12-08). No hay servicio: es un fichero. |
| ¿Cubre mis requisitos? | Sí: varios usuarios a la vez y margen para entrenadores con sus clientes. | Para el prototipo de un solo usuario, sí. Se queda corta si dos personas escriben en el mismo instante: solo admite un escritor a la vez ([sqlite.org/whentouse.html](https://www.sqlite.org/whentouse.html), 2026-12-08). |
| Principal riesgo | Más piezas que configurar en Docker (servicio, credenciales, puerto): más tiempo si algo no arranca. | El fichero de la base de datos queda dentro del contenedor; si no se monta un volumen, se pierde al recrearlo. |

**Decisión y motivo:** elijo **MySQL** porque ya la he usado en el módulo de bases de datos y porque la aplicación está pensada para varias personas a la vez (entrenadores y sus clientes), cosa que SQLite no cubre con varios escritores. El coste de configurarla se compensa con Docker. **Lo que pierdo:** un servicio más que levantar y más piezas donde puede fallar el arranque.

## 3. Partes del proyecto (CE 2c)

| Parte | Qué contiene | Requisitos que cubre |
|---|---|---|
| [RELLENAR] | | |

## 4. Objetivos y alcance (CE 2d)

| Objetivo | Cómo se mide |
|---|---|
| OBJ-01 · Que una persona cree una rutina de ejercicio con ejercicios y series/reps | La prueba **P-02**: creación de rutina → persistencia → listado |
| OBJ-02 · Que una persona registre una sesión de entrenamiento con ejercicios, series, repeticiones y carga | La prueba **P-03**: registro de sesión → actualización del historial |
| OBJ-03 · Que una persona acceda a su información con sus propias credenciales | La prueba **P-01**: alta válida → cuenta activada; credenciales correctas → acceso concedido |

| Entra en el proyecto | No entra (y por qué) |
|---|---|
| Registro y acceso de usuarios (RF-01) | Nutrición y dietas: no es el objetivo del proyecto |
| Crear y listar rutinas con ejercicios, series y repeticiones (RF-02) | Pagos o suscripciones: no hay modelo de negocio |
| Registrar sesiones con series, repeticiones y peso (RF-03), fuera de la primera versión mínima pero dentro del proyecto | Gráficas de la evolución (historial frente a la actividad actual): en la primera versión no habrá datos de sesiones, porque RF-03 queda fuera del MVP. Van a una versión posterior, con su propio requisito |
| Interfaz accesible nivel AA (RNF-04) | App móvil nativa: con la web se cubre lo mismo |
| — | Notificaciones push: no aportan a la primera versión |
| — | Compartir rutinas entre usuarios: no está en las necesidades detectadas |
| — | Integración con relojes o pulseras: compleja y sin datos fiables |

## 5. Recursos (CE 2e)

*Semana del 3-dic. Recursos materiales y personales, con cantidades.*

## 6. Presupuesto (CE 2f)

*Semana del 3-dic. Presupuesto desglosado y coherente con los recursos.*

## 7. Financiación (CE 2g)

*Semana del 3-dic. Cuánto dinero hace falta para empezar y de dónde sale.*

## 8. Documentación de diseño (CE 2h)

### 8.1 Contexto: quién usa el sistema y con qué se conecta

```mermaid
flowchart LR
    P["Persona que entrena"] -->|"crea rutinas, registra sesiones y consulta su historial"| S["controlFit"]
    S -->|"guarda y lee usuarios, rutinas y sesiones"| B[("MySQL")]
```

**Cómo leerlo:** la persona que entrena usa controlFit para crear sus rutinas, apuntar cada sesión con sus series, repeticiones y peso, y consultar su historial. La aplicación guarda todos esos datos en una base de datos MySQL.

**Fuera del contexto de esta versión:** el entrenador que consulta las sesiones de sus clientes no aparece, porque la primera versión es de un solo tipo de usuario. Se puede incorporar en una versión posterior, y entonces necesitará su propio requisito.

### 8.2 Partes de la aplicación, datos e interfaz

*Semana del 3-dic.*

## 9. Calidad a controlar (CE 2i)

*Semana del 3-dic. Aspectos de calidad (accesibilidad, rendimiento, seguridad...) con su umbral.*
