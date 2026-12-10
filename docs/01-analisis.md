- # 01 · Análisis y documentación inicial (RA1)

  > Proyecto: **ControlFit** — aplicación web para crear rutinas, registrar ejercicios, controlar series y repeticiones, anotar pesos y consultar la evolución del entrenamiento.

  ## 1. Sector y empresas (CE 1a, 1b)

  ### 1.1. Clasificación del sector y empresas

  El sector analizado es el **fitness y la gestión del entrenamiento físico**, y más concretamente el subsector de las aplicaciones que ayudan a planificar, registrar y controlar las **sesiones de entrenamiento** (en especial de fuerza) y a consultar su evolución.

  Se han identificado **6 empresas** del sector, clasificadas por sus características organizativas y el tipo de producto o servicio que ofrecen:

  | N.º  | Empresa / producto | Producto o servicio                                          | Tipo de organización      |
  | ---- | ------------------ | ------------------------------------------------------------ | ------------------------- |
  | 1    | Gympass            | Plataforma **B2B2C**: el gimnasio/entrenador ofrece sus servicios de control a los deportistas | Corporación internacional |
  | 2    | ClassPass          | **Marketplace B2C** de clases y entrenamientos               | Startup                   |
  | 3    | Fitbod             | **App B2C** personalizada de entrenamiento                   | Startup                   |
  | 4    | TrainingPeaks      | **App B2C** de planificación y registro de entrenamiento deportivo | Startup                   |
  | 5    | Zebris             | **Hardware + app** de conteo y registro para el entrenamiento de fuerza | Startup                   |
  | 6    | Nike Training Club | **App B2C** de entrenamientos guiados                        | Corporación               |

  ### 1.2. Empresa tipo: Gympass

  Se detalla con el detalle solicitado la **empresa tipo** del sector: **Gympass**.

  ```mermaid
  flowchart TB
      CEO["Dirección / Dirección deportiva"]
      CEO --> COO["Dirección Operaciones"]
      CEO --> CDO["Dirección Desarrollo"]
      CEO --> CMO["Dirección Marketing"]
      CEO --> CVO["Dirección Ventas y Cuentas"]
      COO --> OPS["Operaciones y comunidad"]
      COO --> SUP["Atención al cliente y soporte"]
      CDO --> DEV["Equipo de desarrollo"]
      CMO --> ADS["Marketing digital y contenidos"]
      CVO --> SAL["Equipos comerciales"]
  ```

  | Departamento                    | Funciones                                                    |
  | ------------------------------- | ------------------------------------------------------------ |
  | Dirección / Dirección deportiva | Estrategia del producto, visión y objetivos del negocio.     |
  | Dirección Operaciones           | Gestión de comunidades, despliegue y coordinación de los servicios. |
  | Dirección Desarrollo            | Ingeniería de producto y evolución de la plataforma.         |
  | Dirección Marketing             | Captación, contenidos y comunicación.                        |
  | Dirección Ventas y Cuentas      | Negociación con gimnasios y entrenadores clientes.           |
  | Atención al cliente y soporte   | Soporte y atención de la comunidad.                          |

  ## 2. Necesidades y oportunidades (CE 1c, 1d)

  ### 2.1. Necesidades más demandadas

  Del análisis del sector se extraen las siguientes necesidades:

  | ID   | Necesidad                                                    | Prioridad  | Criterio de priorización                                     | Fuente                                |
  | ---- | ------------------------------------------------------------ | ---------- | ------------------------------------------------------------ | ------------------------------------- |
  | N-01 | Personas que acuden al gimnasio a entrenar con pesas y que **no disponen de un registro digital** de sus sesiones (ejercicios, series, repeticiones, cargas). | **Must**   | Alta frecuencia de uso y alto impacto sobre la constancia y el progreso. | Encuestas y observación en gimnasios. |
  | N-02 | Entrenadores y profesionales del fitness que **gestionan el control** de sus clientes (rutinas, sesiones, evolución). | **Should** | Impacto medio-alto, depende del modelo de negocio del entrenador. | Estudios del sector.                  |
  | N-03 | Personas que buscan **control y ajuste de carga** a lo largo del tiempo. | **Could**  | Impacto alto a medio plazo.                                  | Datos de mercado.                     |

  **Criterio de priorización** empleado: frecuencia de uso, impacto en el resultado buscado y esfuerzo previsto para cubrir la necesidad con una solución digital.

  ### 2.2. Oportunidades de negocio

  La necesidad priorizada (N-01) se considera la **oportunidad principal** del proyecto: la digitalización del control de las **sesiones de entrenamiento de fuerza**. El **dato cuantitativo** que la sustenta es el tamaño estimado del **mercado global de aplicaciones de fitness** (del orden de los **4.000 millones de euros**, estimación de informes sectoriales que deberá verificarse en sus fuentes), lo que avala la viabilidad de una solución especializada en este nicho.

  **Fuente del dato cuantitativo** (fecha de acceso: **2026-11-26**):

  - **Statista** — [Fitness Apps - Worldwide](https://www.statista.com/outlook/hmo/digital-health/digital-fitness-well-being/health-wellness-coaching/fitness-apps/worldwide/): el mercado global de **fitness apps** se valoró en **9.120 M$** (USD) en 2026 y se prevé que alcance **15.450 M$** en 2031 (CAGR 11,12 %). Estado: `leído`.
  - **Grand View Research** — [Fitness Apps Market](https://www.grandviewresearch.com/industry-analysis/fitness-app-market): el mercado se valoró en **12.100 M$** en 2025, **13.900 M$** en 2026 y se prevé **33.600 M$** para 2033 (CAGR 13,4 %). Estado: `sin leer` (no pude abrir la página en este momento).

  **Sobre la cifra:** la estimación del **mercado global de aplicaciones de fitness** en **4.000 millones de euros** es una aproximación del sector. Con las fuentes consultadas (2026-11-26) los valores publicados están en torno a los **9.120 M$** (Statista, 2026) y los **12.100 M$** (Grand View Research, 2025); **queda pendiente** contrastar la cifra con la fuente original antes de usarla en la memoria.

  ## 3. Tipo de proyecto elegido (CE 1e)

  Se ha elegido como respuesta del proyecto la **aplicación web ControlFit**, que da respuesta a la necesidad de llevar el control de las sesiones de entrenamiento (rutinas, series, repeticiones, cargas) y de consultar la evolución.

  Hoy esa tarea se hace en **libreta o hoja de cálculo**. No es un tipo de proyecto de software, pero es la referencia que hay que batir: no avisa de la progresión y los datos no se consultan con comodidad.

  Se han comparado **tres tipos de respuesta** con los mismos cuatro criterios: coste, tiempo, encaje con lo que sé y encaje con los módulos de 2.º.

  | Criterio | Aplicación web (ControlFit) | App móvil nativa (Kotlin) | Apps comerciales existentes |
  | --- | --- | --- | --- |
  | **Coste** | 0 € en licencias: Java 21, Spring Boot, MySQL y Docker no se pagan (licencias sin comprobar al detalle). El gasto real es mi tiempo y, si se publica, el alojamiento | Herramientas gratuitas (Android Studio, Kotlin). Publicar en la tienda exige una cuenta de desarrollador de pago (importe sin comprobar) | Suscripción o versión de pago por usuario (importes sin comprobar) |
  | **Tiempo** | Medio-alto: interfaz, servidor, base de datos y despliegue, pero todo con material del ciclo | Alto: lenguaje, entorno y emulador nuevos, más la revisión de la tienda | Nulo en desarrollo, pero no queda nada que construir ni que defender |
  | **Encaje con lo que sé** | Alto en HTML, CSS y JavaScript (`bien`); bajo en Java y SQL (`algo`) y Docker (`algo`) | Bajo: no he usado Kotlin; Java, `algo`; la interfaz no se hace con HTML ni CSS | Ninguno: no se construye nada |
  | **Encaje con los módulos** | Cubre los cuatro: 0612, 0613, 0614 y 0615 | Solo roza 0612 y 0615; no toca 0613 ni 0614 | Ninguno |

  **Decisión y motivo:** elijo la **aplicación web ControlFit** porque es el único tipo que cubre los cuatro módulos de 2.º y el que más se apoya en lo que ya sé (HTML, CSS y JavaScript), dejando Java y MySQL como lo que me toca aprender. **Descarto la app móvil nativa** porque no toca 0613 ni 0614 y me obligaría a aprender Kotlin y un entorno nuevos con el plan del MVP ya justo; el uso en el gimnasio se cubre con la web abierta en el móvil. **Descarto adaptar una app comercial** porque no hay nada que construir ni que documentar: el proyecto tiene que ser mío.

  ControlFit se posiciona en el **nicho del control personal de la sesión de fuerza**, frente a las soluciones del apartado 2 del [`01b-sota.md`](01b-sota.md).

  ## 4. Requisitos y restricciones (CE 1f)

  ### 4.1. Requisitos

  | ID      | Requisito                                                    | Tipo (funcional / no funcional / restricción) | Cómo se verifica                                             |
  | ------- | ------------------------------------------------------------ | --------------------------------------------- | ------------------------------------------------------------ |
  | RF-01   | El sistema permite **registrar un usuario** con credenciales de acceso y **autenticarlo** para acceder a su información. | funcional                                     | Prueba **P-01**: alta de usuario válida → cuenta activada; formato de correo inválido → rechazada; credenciales correctas → acceso concedido. |
  | RF-02   | El sistema permite **crear una rutina de ejercicio** para el usuario, con ejercicios y series/reps. | funcional                                     | Prueba **P-02**: creación de rutina → persistencia → listado para el usuario. |
  | RF-03   | El sistema permite **registrar una sesión de entrenamiento** con ejercicios, series, repeticiones y carga (peso). | funcional                                     | Prueba **P-03**: registro de sesión → actualización del historial. Fuera de la MVP (no es esencial en la primera versión mínima, según `00-documentoInicio.md`). |
  | RNF-01  | El sistema responde a las operaciones del dominio en **menos de 2 s**. | no funcional                                  | Prueba manual con cliente HTTP y medición del tiempo.        |
  | RNF-02  | Las contraseñas se almacenan con **hash** y las sesiones se gestionan por el servidor. | no funcional                                  | Verificación del valor almacenado en la base de datos (no legible en texto plano). |
  | RNF-03  | La interfaz permite completar las operaciones de creación de rutina y registro de sesión sin pasos redundantes. | no funcional                                  | Verificación con recorrido de usuario.                       |
  | RNF-04  | La interfaz es **accesible** (navegación por teclado, contraste, etiquetas). | no funcional                                  | Verificación con checklist de accesibilidad.                 |
  | REST-01 | El desarrollo se realizará con **Java 21 y Spring Boot**, sobre **base de datos SQL**, según lo previsto en el documento de inicio. | restricción                                   | Revisión del código y del entorno de desarrollo.             |
  | REST-02 | La **versión mínima funcional** debe estar disponible antes del **31-mar-2027**. | restricción                                   | Seguimiento con el tablero Kanban (GitHub Projects).         |

  ### Objetivos

  | ID     | Objetivo                                                                                                      | Cómo se mide                                                                                     |
  | ------ | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
  | OBJ-01 | Que una persona cree una rutina de ejercicio con ejercicios y series/reps                                     | La prueba **P-02**: creación de rutina → persistencia → listado                                 |
  | OBJ-02 | Que una persona registre una sesión de entrenamiento con ejercicios, series, repeticiones y carga               | La prueba **P-03**: registro de sesión → actualización del historial                            |
  | OBJ-03 | Que una persona acceda a su información con sus propias credenciales                                           | La prueba **P-01**: alta válida → cuenta activada; credenciales correctas → acceso concedido       |

  ### 4.2. Matriz de trazabilidad

  | Objetivo                                | Requisito | Caso de uso | Pantalla o endpoint | Prueba o indicador |
  | --------------------------------------- | --------- | ----------- | ------------------- | ------------------ |
  | OBJ-01 · Gestionar rutinas de ejercicio | RF-02     | pendiente   | pendiente           | P-02               |
  | OBJ-02 · Registrar una sesión de entrenamiento | RF-03 | pendiente | pendiente | P-03 |
  | OBJ-03 · Acceder con credenciales propias | RF-01   | pendiente   | pendiente           | P-01               |

  ## 5. Obligaciones fiscales, laborales y de prevención (CE 1g)

  El proyecto es **personal**: lo desarrollo yo, sin empresa, sin personas contratadas y sin actividad económica. Por eso la mayoría de obligaciones **no me obligan**, y lo justifico con su norma. La excepción es la **protección de datos**, porque la aplicación guardará cuentas de usuario.

  | Obligación | Norma | Qué implica en ControlFit | Estado | Fuente y fecha de acceso |
  | --- | --- | --- | --- | --- |
  | Laboral | RDL 2/2015, texto refundido de la Ley del Estatuto de los Trabajadores | No hay relación laboral por cuenta ajena: no contrato a nadie ni hay nóminas, altas ni convenio que aplicar | `sin leer` | [BOE-A-2015-11430](https://www.boe.es/buscar/act.php?id=BOE-A-2015-11430) — 2026-12-08 |
  | Protección de datos | Reglamento (UE) 2016/679 (RGPD) y LO 3/2018 (LOPDGDD) | **Me obliga si la app se usa con datos reales.** En el proyecto usaré datos ficticios, pero la diseño para cumplir: informar de la finalidad, pedir consentimiento, guardar el mínimo dato y permitir acceso, rectificación y supresión. Las contraseñas van con hash (RNF-02) | `sin leer` | [BOE-A-2018-16673](https://www.boe.es/buscar/act.php?id=BOE-A-2018-16673) — 2026-12-08 |
  | Prevención de riesgos | Ley 31/1995, de Prevención de Riesgos Laborales | No me obliga como empresario porque no tengo trabajadores. Al trabajar con pantallas, aplico ergonomía y pausas por mi cuenta | `sin leer` | [BOE-A-1995-24292](https://www.boe.es/buscar/act.php?id=BOE-A-1995-24292) — 2026-12-08 |

  **Fiscal:** al no haber actividad económica ni facturación no hay alta censal ni declaración de IVA o IRPF. Si el proyecto se convirtiera en negocio, habría que darse de alta (modelo 036/037) y declarar. **Falta fuente**: no he comprobado la norma que regula el alta censal, así que lo dejo dicho sin enlace antes que inventarlo.

  ## 6. Ayudas y subvenciones (CE 1h)

  **Ayuda identificada: Programa Kit Digital**, en el marco de **Next Generation EU**, gestionado por **Red.es**.

  **Ficha de la ayuda** (comprobada en el BOE el 2026-12-08; lo que no he podido comprobar queda marcado):

  | Dato | Contenido | Fuente y estado |
  | ---- | --------- | --------------- |
  | Ayuda | **Programa Kit Digital**: ayudas para la digitalización de pymes, microempresas y personas en situación de autoempleo | [BOE-A-2026-2070](https://www.boe.es/buscar/doc.php?id=BOE-A-2026-2070) — 2026-12-08 · `leído` |
  | Norma que la regula | **Orden TDF/39/2026, de 26 de enero**, que modifica las bases reguladoras (**Orden ETD/1498/2021, de 29 de diciembre**). BOE núm. 25, de 28-01-2026; en vigor desde el 29-01-2026 | misma fuente — 2026-12-08 · `leído` |
  | Quién la gestiona | **Red.es** | misma fuente — 2026-12-08 · `leído` |
  | Quién puede pedirla | Pymes, microempresas y personas en situación de autoempleo | misma fuente — 2026-12-08 · `leído` |
  | Qué cubre | Soluciones de digitalización: sitio web, comercio electrónico, gestión de procesos, factura electrónica, ciberseguridad, etc. | misma fuente — 2026-12-08 · `leído` |
  | Presupuesto | **3.067.000.000 €** (inversión 3, componente 13) | misma fuente — 2026-12-08 · `leído` |
  | Cuánto por beneficiario | **12.000 €** (segmento I), **6.000 €** (segmento II) y **3.000 €** (segmento III): pendiente de comprobar | `sin leer` |
  | Plazo | **Sin fecha de cierre fija**: las bases se aplican a las ayudas que se convoquen hasta el **agotamiento total de los fondos** del Programa (art. 4) | misma fuente — 2026-12-08 · `leído` |
  | Cómo se solicita | Vía telemática en la sede electrónica del programa | `sin leer` |

  ## 7. Guion de trabajo (CE 1i)

  Fechas copiadas de `docs/fases-del-proyecto.md` del repositorio del curso el 2026-11-19; son **provisionales** hasta que se apruebe el calendario del centro. No hay tablero de GitHub Projects todavía: **pendiente**.

  | Fase | Fechas | Tareas principales | Responsable | Hito |
  | ---- | ------ | ------------------- | ----------- | ---- |
  | 1 · Análisis | 6-nov a 26-nov-2026 | Documentación inicial, análisis y estado del arte | Ihhael; el tutor revisa el PR | **H1** 26-nov |
  | 2 · Diseño | 26-nov a 10-dic-2026 | Diseño y planificación | Ihhael | sin hito |
  | 3 · Planificación | 10-dic a 21-ene-2027 | Cronograma, riesgos y presupuesto | Ihhael | **H2** 21-ene |
  | 4 · Implementación | 21-ene a 31-mar-2027 | Desarrollo, pruebas y despliegue | Ihhael | sin hito |
  | 5 · Pruebas | 1-abr a 23-abr-2027 | Pruebas y despliegue | Ihhael | sin hito |
  | 6 · Despliegue | 26-abr a 7-may-2027 | Publicación y guía de uso | Ihhael | sin hito |
  | 7 · Seguimiento, control y cierre | 11-feb a 18-jun-2027 | Registro semanal, memoria y defensa | Ihhael; el tutor evalúa | **H3** 7-may |

  ## 8. Glosario

  | Término    | Definición                                                   | Sinónimos que NO uso                                         |
  | ---------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
  | Rutina     | Secuencia ordenada de ejercicios con sus series y repeticiones. | Plan.                                                        |
  | Serie      | Unidad de trabajo dentro de un ejercicio (con su carga y repeticiones). | Set.                                                         |
  | Repetición | Una ejecución de la serie.                                   | —                                                            |
  | Carga      | Peso o resistencia aplicada en una serie.                    | Peso (uso «peso» solo como adjetivo: peso corporal).         |
  | Sesión     | Registro de una actuación de entrenamiento.                  | Entrenamiento (lo uso como acción/adjetivo, no como sinónimo del registro). |

  ---

  ## Criterios de evaluación de este documento (RA1, texto literal)

  - **1a)** Se han clasificado las empresas del sector por sus características organizativas y el tipo de producto o servicio que ofrecen.
  - **1b)** Se han caracterizado las empresas tipo indicando la estructura organizativa y las funciones de cada departamento.
  - **1c)** Se han identificado las necesidades más demandadas a las empresas.
  - **1d)** Se han valorado las oportunidades de negocio previsibles en el sector.
  - **1e)** Se ha identificado el tipo de proyecto requerido para dar respuesta a las demandas previstas.
  - **1f)** Se han determinado las características específicas requeridas al proyecto.
  - **1g)** Se han determinado las obligaciones fiscales, laborales y de prevención de riesgos y sus condiciones de aplicación.
  - **1h)** Se han identificado posibles ayudas o subvenciones para la incorporación de nuevas tecnologías de producción o de servicio que se proponen.
  - **1i)** Se ha elaborado el guión de trabajo que se va a seguir para la elaboración del proyecto.
