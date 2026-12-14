# A2. Viabilidad y planificación inicial del proyecto

**Proyecto Intermodular · 1.º ASIR · SA1 · RA1 (CE g, h, i)**
**Empresa:** CyberNova · **Proyecto:** Diseño del sistema informático empresarial de CyberNova (definido en la [A1](A1-analisis-empresa.md))

> **Pregunta que responde este documento:** ¿podemos poner en marcha el proyecto que definimos en la A1 y cómo debemos organizarnos para desarrollarlo?

## Índice

- [0. Punto de partida (resumen de la A1)](#0-punto-de-partida-resumen-de-la-a1)
- [Bloque 1. Condicionantes del proyecto](#bloque-1-condicionantes-del-proyecto)
  - [1.1. Aspectos fiscales](#11-aspectos-fiscales)
  - [1.2. Aspectos laborales](#12-aspectos-laborales)
  - [1.3. Prevención de riesgos laborales](#13-prevención-de-riesgos-laborales)
- [Bloque 2. Ayudas y subvenciones](#bloque-2-ayudas-y-subvenciones)
- [Bloque 3. Guion y planificación del proyecto](#bloque-3-guion-y-planificación-del-proyecto)
- [4. Conclusión: ¿es viable el proyecto?](#4-conclusión-es-viable-el-proyecto)
- [5. Fuentes consultadas](#5-fuentes-consultadas)

---

## 0. Punto de partida (resumen de la A1)

Todo lo que aparece en este documento se ha pensado para estas características de CyberNova:

| Dato de la A1 | Por qué importa en la A2 |
|---|---|
| Empresa de ciberseguridad (forense, auditorías, pentesting, Big Data) | Maneja datos muy sensibles de clientes: condiciona la confidencialidad del personal y el tipo de ayudas a las que puede optar. |
| 30 trabajadores (Alcoi 12, Barcelona 6, Madrid 6, Vigo 6) | Es una **pequeña empresa** (menos de 50 trabajadores). Esto influye en impuestos, ayudas y prevención. |
| 4 sedes en 4 comunidades autónomas distintas (C. Valenciana, Cataluña, Madrid, Galicia) | Las ayudas autonómicas dependen de dónde esté cada sede. Los festivos locales también cambian. |
| 2 edificios por sede, CPD en el Edificio 1 con **3 servidores físicos y 6 virtuales** | Compra de hardware (IVA, amortización) y riesgos al montar rack, SAI y cableado. |
| Requisitos RF-01 a RF-07 y RNF-01 a RNF-05 (VPN, VLAN, copias, SAI ≥ 30 min, disponibilidad 99,9 %) | La planificación tiene que incluir tareas que permitan cumplirlos y **probarlos**. |

---

## Bloque 1. Condicionantes del proyecto

No pretendemos hacer un estudio jurídico. Hemos buscado **solo las obligaciones que realmente afectan a nuestro proyecto** y explicamos qué cambia en él por cada una.

### 1.1. Aspectos fiscales

El proyecto supone comprar servidores, switches, puntos de acceso, SAI, cortafuegos y licencias para 4 sedes, y contratar algunos servicios externos (instalador eléctrico, transporte, quizá consultoría). Estos son los aspectos fiscales que afectan a esas compras:

| Ámbito | Obligación o condicionante | ¿Cómo afecta al proyecto? | Medida o actuación necesaria |
|---|---|---|---|
| Fiscal | **IVA en las compras (21 %)**. CyberNova es una sociedad que factura con IVA, así que el IVA que paga a sus proveedores (*IVA soportado*) lo puede deducir en la declaración trimestral (modelo 303). | El coste real del hardware es la **base imponible**, no el precio con IVA. Pero el IVA hay que **pagarlo al proveedor en el momento de la compra** y no se recupera hasta la declaración del trimestre. *Ejemplo orientativo:* un pedido de 10.000 € de base supone pagar 12.100 € y recuperar 2.100 € meses después. Esto afecta a la **tesorería** del proyecto. | Exigir siempre **factura completa** a nombre de CyberNova (NIF, desglose del IVA). Finanzas debe prever el dinero que hay que adelantar. En el presupuesto del proyecto se trabajará **sin IVA**. |
| Fiscal | **Amortización de los equipos y del software** (Ley 27/2014 del Impuesto sobre Sociedades). Los equipos informáticos no son un gasto de un solo año: se reparten en varios años. Según la tabla oficial, los *equipos para procesos de información* se amortizan como máximo un 25 % anual (máximo 8 años) y los *sistemas y programas informáticos* un 33 % anual (máximo 6 años). | Los servidores, switches y SAI son **inmovilizado** de la empresa. Su coste se descuenta del Impuesto sobre Sociedades poco a poco. Como CyberNova es pequeña (cifra de negocio por debajo de 10 millones de euros, que es lo que suponemos), puede aplicar la **amortización acelerada** (el doble del coeficiente) y descontar el gasto antes. | Crear un **inventario de activos** con fecha de compra, coste y vida útil. Lo puede llevar el SAT junto al control de almacén que ya describimos en la A1. Así Finanzas sabe qué amortizar y cuándo renovar los equipos. |
| Fiscal | **Licencias y servicios en la nube**: una licencia perpetua es un activo (se amortiza), pero una **suscripción** (soporte anual, SaaS, licencia del cortafuegos) es un gasto del año. Si el proveedor está en otro país de la UE, se aplica la **inversión del sujeto pasivo**: CyberNova se *autorrepercute* el IVA y lo declara en los modelos 303 y 349. | Al elegir sistemas operativos, hipervisor, antivirus o herramientas SIEM no solo cuenta el precio: también **cómo se paga**. Las suscripciones son un **coste que se repite cada año** y hay que tenerlo en cuenta. | En la tarea de elección de SO y software (T06) anotaremos para cada licencia: tipo (perpetua o suscripción), coste anual y país del proveedor. Siempre que cumpla los requisitos, daremos preferencia al **software libre** (Linux, herramientas de monitorización libres), como ya planteamos en la A1. |
| Fiscal | **Retención de IRPF** si se contrata a un **profesional autónomo** (por ejemplo, un consultor o un ingeniero que firme un informe técnico): CyberNova debe retener normalmente el **15 %** de su factura e ingresarlo en Hacienda (modelo 111 trimestral y resumen anual 190). | Es una **gestión administrativa** que tiene que hacer Finanzas. No sube el coste, pero si no se hace, la empresa puede recibir una sanción. | Antes de contratar un servicio externo, comprobar si el proveedor es una empresa o un profesional autónomo. Finanzas aplicará la retención cuando corresponda. |
| Fiscal | **Facturación: Verifactu y factura electrónica.** El Ministerio de Hacienda anunció el 5 de octubre de 2026 que aplaza hasta **octubre de 2028** la obligación de usar programas de facturación adaptados a Verifactu (RD 1007/2023). La factura electrónica entre empresas también será obligatoria para la mayoría de pymes desde **octubre de 2028**. | El proyecto incluye **aplicaciones de gestión** para Finanzas y Administración (A1). Si ahora elegimos un programa de facturación que no está preparado, habrá que cambiarlo en menos de dos años. | Pondremos como requisito que el software de facturación sea **compatible con Verifactu y con la factura electrónica**. Antes de la entrega final volveremos a revisar el calendario, porque ha cambiado varias veces. |
| Fiscal | **Tributación de las subvenciones.** Si CyberNova consigue una ayuda (Bloque 2), esta cuenta como **ingreso** en el Impuesto sobre Sociedades. El **IVA recuperable no se subvenciona**. | La ayuda no reduce el coste al 100 %: una parte vuelve a Hacienda como impuesto, y solo se calcula sobre la **base sin IVA**. | Calcular siempre el ahorro real de la ayuda sobre la base imponible. Finanzas la contabilizará al mismo ritmo que la amortización del equipo subvencionado. |

**Conclusión fiscal:** los impuestos no impiden hacer el proyecto, pero obligan a **(1)** presupuestar sin IVA y prever el dinero que se adelanta, **(2)** llevar un inventario de activos, **(3)** distinguir entre licencias y suscripciones y **(4)** elegir software de facturación que ya cumpla Verifactu.

### 1.2. Aspectos laborales

#### a) Perfiles profesionales necesarios y quién hace cada parte

Según la A1, CyberNova tiene **18 personas en Ciberseguridad e Informática** (Producción, SAT y Almacén). La mayoría del proyecto lo puede hacer **personal propio**, pero hay trabajos que **por ley o por seguridad** deben hacerlos empresas externas.

| Perfil necesario | Tareas del proyecto | ¿Propio o externo? | Justificación |
|---|---|---|---|
| Responsable / coordinador/a del proyecto | Planificación, compras, seguimiento, relación con proveedores | **Propio** (Ciberseguridad e Informática + apoyo de Finanzas) | Conoce la empresa y sus necesidades. |
| Técnico/a de hardware y CPD | Dimensionar servidores, montar rack, SAI | **Propio** (SAT) | El SAT ya administra el CPD (A1). |
| Administrador/a de redes | VLAN, direccionamiento, firewall, VPN, Wi‑Fi | **Propio** | Es una parte clave del negocio: una empresa de ciberseguridad debe controlar su propia red. |
| Administrador/a de sistemas | Hipervisor, 6 MV por sede, directorio, copias, monitorización | **Propio** | Igual que la anterior. |
| Desarrollador/a web y de bases de datos | Web corporativa, portal de clientes, BD de incidencias | **Propio** | Hay perfiles técnicos suficientes en Producción. |
| **Instalador/a electricista autorizado/a** | Cuadro eléctrico del CPD, líneas para el rack y el SAI | **Externo (obligatorio)** | La instalación eléctrica debe hacerla una empresa instaladora habilitada según el Reglamento Electrotécnico de Baja Tensión. Nuestro personal no tiene esa habilitación. |
| Instalador/a de cableado y fibra (opcional) | Tendido de fibra entre edificios, fusión de fibra y certificación del cableado | **Externo recomendado** | Hacen falta herramientas caras (fusionadora, certificador) que no compensa comprar para una sola vez. |
| Transporte de equipos pesados | Llevar racks y SAI a las 4 sedes | **Externo** | Hacen falta medios mecánicos y personal formado para mover cargas. |

#### b) Obligaciones laborales que afectan al proyecto

| Ámbito | Obligación o condicionante | ¿Cómo afecta al proyecto? | Medida o actuación necesaria |
|---|---|---|---|
| Laboral | **Convenio colectivo aplicable**: el *XIX Convenio colectivo estatal de empresas de consultoría, tecnologías de la información y estudios de mercado y de la opinión pública* (BOE 16/04/2025), que incluye a las empresas de servicios informáticos. | Fija los **grupos profesionales, salarios mínimos, jornada y vacaciones**. Si hay que contratar a alguien (por ejemplo, para llegar a los 45 empleados del RNF-05), su sueldo y su categoría deben cumplir el convenio. Como es estatal, es **el mismo en las 4 sedes**. | RR. HH. clasificará los nuevos puestos (técnico/a de sistemas, de redes…) según el convenio y usará sus tablas salariales para calcular el coste del personal. |
| Laboral | **Reparto de funciones y responsabilidades.** Cuando termine la implantación, alguien tiene que **mantener** el sistema. | Si no se decide quién se encarga de cada servicio, nadie lo mantendrá. Esto pone en peligro los requisitos de disponibilidad (RNF-04) y de monitorización (RF-05). | Se asignará un responsable a cada servicio: SAT (servidores, copias, incidencias), sala de vigilancia (recibe las alertas de RF-05, 24 h), responsable de redes (firewall y VPN). Quedará escrito en la documentación final (T33). |
| Laboral | **Guardias y disponibilidad.** Para dar un 99,9 % de disponibilidad (RNF-04) hace falta atender fallos **fuera del horario normal**. El Estatuto de los Trabajadores obliga a respetar los **descansos mínimos** (12 h entre jornadas) y el tiempo de guardia se compensa según el convenio o un acuerdo. | Supone un **coste de personal** que se mantiene en el tiempo y hay que organizarlo con un **calendario de guardias** rotativo entre las 4 sedes. | Crear un cuadrante de guardias entre los técnicos de las 4 sedes (así nadie hace guardia todas las semanas) y acordar cómo se compensan. |
| Laboral | **Trabajos fuera de horario durante la implantación.** Las migraciones y los cortes de red se hacen cuando no hay nadie trabajando (noches o fines de semana). Las **horas extraordinarias** tienen un máximo de 80 al año por trabajador y hay que pagarlas o compensarlas con descanso. | Afecta a la **temporalización**: algunas tareas (configurar el firewall, cambiar la red de cada sede) se harán en ventanas de mantenimiento. | Planificar ventanas de mantenimiento, avisar a la plantilla y compensar las horas con descanso siempre que se pueda. |
| Laboral | **Registro de jornada obligatorio** (art. 34.9 del Estatuto, desde 2019). Además, el Gobierno prepara un real decreto para que el registro sea **digital** obligatoriamente. A 2 de diciembre de 2026 todavía no se había publicado en el BOE. | Las horas de implantación y de guardias deben **quedar registradas**. El registro puede ser una de las **aplicaciones de gestión** de RR. HH. que incluye el proyecto. | Incluir en las aplicaciones de RR. HH. un **sistema de fichaje digital** y alojarlo en el CPD (con su copia de seguridad). Así estamos preparados cuando el registro digital sea obligatorio. |
| Laboral | **Teletrabajo y desconexión digital.** La VPN (RF-01) permite trabajar desde fuera de la oficina. Si alguien teletrabaja de forma habitual (al menos el 30 % de la jornada durante 3 meses), la Ley 10/2021 exige un **acuerdo por escrito**. La LOPDGDD (art. 88) reconoce el **derecho a la desconexión digital**. | El acceso remoto no es solo una cuestión técnica: si se usa para teletrabajar, hay **obligaciones laborales** (acuerdo escrito, medios que da la empresa, política de desconexión). | RR. HH. redactará una política de uso del acceso remoto y de desconexión. Las alertas fuera de horario solo se enviarán a quien esté de guardia. |
| Laboral | **Confidencialidad y protección de datos.** Los técnicos tendrán acceso a datos personales (RR. HH.) y a evidencias forenses de clientes. El RGPD y la LOPDGDD obligan a guardar **deber de secreto**. | Hay que limitar **quién puede ver qué**. Esto está muy relacionado con RF-03 (carpetas por departamento con ACL). | Firmar **compromisos de confidencialidad** con el personal técnico y con los proveedores externos. Dar a cada administrador **solo los permisos que necesita** (mínimo privilegio). |
| Laboral | **Festivos locales distintos.** Cada sede tiene su calendario laboral (Alcoi, Barcelona, Madrid, Vigo). | Afecta a la planificación de la réplica en cada sede (T29 a T31). | Revisar el calendario laboral de cada localidad antes de fijar las fechas de cada sede. |

#### c) Formación necesaria

| Destinatarios | Formación | Momento | Cómo |
|---|---|---|---|
| Toda la plantilla (30 personas) | Uso del nuevo usuario corporativo, carpetas compartidas, VPN, sistema de tickets, buenas prácticas de seguridad | Al terminar la implantación en cada sede (T34) | Sesión de unas 2 h y manual de usuario. Puede ser **formación bonificada** con el crédito de formación de FUNDAE. |
| Técnicos/as del SAT y de redes | Hipervisor, firewall, VPN, monitorización y restauración de copias | Antes y durante la implantación | Formación interna y documentación técnica del proyecto (T33). |
| Todo el equipo del proyecto | **Prevención de riesgos** de las tareas de montaje (punto 1.3) | Antes de empezar a montar (T17) | Obligatoria según el art. 19 de la Ley de Prevención de Riesgos Laborales. Se puede organizar con el servicio de prevención de la empresa. |
| Sala de vigilancia | Qué hacer ante cada tipo de alerta del sistema de monitorización | Antes de poner en marcha RF-05 | Procedimiento escrito y simulacro (se aprovechan las pruebas de RF-05). |

### 1.3. Prevención de riesgos laborales

La **Ley 31/1995 de Prevención de Riesgos Laborales** obliga a CyberNova a evaluar los riesgos de cada trabajo, a formar al personal y a darle los equipos de protección necesarios. Además, cuando entren empresas externas (electricista, instaladores de fibra), hay que **coordinar las actividades** con ellas (RD 171/2004).

Estos son los riesgos que aparecen **en las tareas concretas de nuestro proyecto**:

| Ámbito | Riesgo | Tarea del proyecto donde aparece | ¿Cómo afecta al proyecto? | Medida preventiva |
|---|---|---|---|---|
| PRL | **Riesgo eléctrico** (contacto con cuadros, regletas PDU o cables con tensión) | T18 (cuadro y líneas del CPD), montaje del rack | Una descarga puede ser grave o mortal. Ningún técnico de CyberNova puede tocar el cuadro eléctrico. | La instalación eléctrica la hace **solo el instalador autorizado**. Los técnicos trabajan siempre **sin tensión** (equipo apagado y desenchufado) y aplican las *5 reglas de oro* que marca el RD 614/2001. No se usan regletas en cadena. |
| PRL | **SAI y baterías**: pueden tener **tensión aunque estén desenchufados**; las baterías pesan mucho y pueden tener fugas de ácido o soltar gases | T18 (instalación del SAI), mantenimiento | Es un riesgo que solemos olvidar porque el SAI parece un equipo pasivo. | Seguir el manual del fabricante para desconectar y poner en *bypass*. Usar **guantes y gafas** para cambiar baterías. El cuarto del SAI debe estar ventilado. Las baterías gastadas se entregan a un **gestor de residuos**. |
| PRL | **Manipulación manual de cargas**: un servidor de 2U pesa unos 20‑30 kg, un SAI de rack bastante más y un rack vacío más de 100 kg | T15 (recepción), T18, T19, T21 y réplicas | Riesgo de **lesiones de espalda** y de caída de equipos (además, el equipo se puede romper). | Aplicar el RD 487/1997: no levantar en solitario más de 25 kg; los servidores se levantan **entre dos personas**; usar **carretilla o transpalé** para racks y SAI; el transporte grande lo hace la empresa de transporte. |
| PRL | **Instalación del rack**: **vuelco** del rack, **atrapamiento** de dedos en los raíles y **cortes** con bordes metálicos | T18, T21 | Un rack que se vuelca con servidores dentro puede aplastar a una persona. | **Anclar el rack** al suelo o usar los estabilizadores. Montar los equipos **de abajo arriba** (los más pesados, como el SAI, abajo). Sacar **solo un equipo a la vez**. Usar **guantes** de protección mecánica. |
| PRL | **Trabajos de cableado**: **caídas desde escaleras** (al pasar cables por falsos techos y bandejas), **caídas al mismo nivel** (cables por el suelo), polvo en los falsos techos | T19 (Edificio 1, Edificio 2 y enlace entre ellos) | Es la tarea con más riesgo de caída y la hacen varios técnicos a la vez. | Usar escaleras en buen estado y bien apoyadas, **nunca trabajar solo** en altura, señalizar la zona, recoger los cables por canaletas y no dejarlos por el suelo, y usar mascarilla si hay mucho polvo. |
| PRL | **Fibra óptica**: **astillas de fibra** que se clavan en la piel o los ojos y **luz láser invisible** en los conectores | T19 (enlace de fibra entre edificios) | El enlace de al menos 1 Gbps entre edificios (RF-02) se hará con fibra. | **Gafas de protección**, recipiente para tirar los restos de fibra y **no mirar nunca** un conector de fibra activo. La fusión la hace el instalador externo. |
| PRL | **Uso de herramientas** (crimpadora, pelacables, cúter, taladro para canaletas): cortes y proyección de partículas | T19, T21 | Riesgo leve pero frecuente. | Usar herramientas adecuadas y en buen estado, **gafas** al taladrar, guardar las herramientas cuando no se usan. |
| PRL | **Sistema de extinción por gas en el CPD** (si se instala en el diseño, T05): una descarga puede dejar **sin oxígeno** la sala | T05, T18 y trabajos en el CPD | El CPD es donde los técnicos pasan más tiempo durante la implantación. | Señalizar la sala, enseñar a todos qué significa la alarma previa a la descarga y **salir inmediatamente**. Bloquear el disparo automático mientras se trabaja dentro (según el procedimiento del instalador). |
| PRL | **Ruido y temperatura en el CPD** (ventiladores de los servidores, aire acondicionado frío) | T21, T22 y pruebas | Estar muchas horas seguidas en el CPD cansa y puede afectar al oído. | Configurar los servidores **en remoto** desde un puesto fuera del CPD siempre que se pueda, hacer pausas y usar protección auditiva si el ruido es alto. |
| PRL | **Pantallas de visualización (PVD)**: fatiga visual y problemas posturales | Todas las tareas de diseño, configuración y documentación; la sala de vigilancia todo el día | Es el riesgo que más horas afecta al equipo del proyecto. | Aplicar el RD 488/1997: pantalla y silla regulables, **pausas** periódicas, buena iluminación. |
| PRL | **Orden y limpieza**: cajas, plásticos y cables en el suelo, que provocan tropiezos y aumentan el **riesgo de incendio** | T15, T18, T19 (llegan muchos embalajes) | Durante el montaje la zona de trabajo se llena de cajas. | Retirar los embalajes cada día y no acumular cartón dentro del CPD. Los equipos viejos se entregan a un **gestor de residuos electrónicos (RAEE)**. |
| PRL | **Trabajo en solitario o fuera de horario** (ventanas de mantenimiento, guardias) | Implantación y mantenimiento | Si alguien tiene un accidente solo en el CPD de noche, puede que nadie se entere. | Avisar siempre a la **sala de vigilancia** al entrar y salir del CPD. Para tareas con riesgo (rack, electricidad), trabajar siempre **al menos dos personas**. |
| PRL | **Coordinación con empresas externas** (electricista, instalador de fibra, transportista) | T17, T18, T19 | Dos empresas trabajando en la misma sala pueden ponerse en peligro mutuamente. | Antes de empezar, intercambiar información sobre riesgos y medidas, como exige el RD 171/2004. Un responsable de CyberNova (R1) coordina a todos. |

**Equipos de protección individual (EPI) que hay que tener antes de empezar:** guantes de protección mecánica, gafas de seguridad, calzado de seguridad para mover cargas, mascarilla para el polvo y protección auditiva para el CPD.

---

## Bloque 2. Ayudas y subvenciones

### 2.1. Cómo hemos buscado

Como CyberNova tiene sedes en **4 comunidades autónomas**, hemos buscado ayudas **estatales** y **autonómicas** de digitalización, siempre en **fuentes oficiales** (BOE, DOGV, DOG, webs de los organismos). Primero comprobamos si **CyberNova cumple los requisitos**, y después qué parte del proyecto podría financiarse.

| Ayuda revisada | Organismo | ¿Sirve para CyberNova? | Motivo |
|---|---|---|---|
| **Kit Digital** | Red.es (Gobierno de España) | ❌ No | El plazo de solicitud del programa terminó a finales de octubre de 2025. |
| **Kit Consulting** | Red.es | ❌ No | El plazo para formalizar los acuerdos de la convocatoria vigente terminó el 31/05/2026. Además, solo cubre **asesoramiento**, no compra de equipos. |
| **DIGITALIZA‑CV 2026** (sede de Alcoi) | IVACE+i (Generalitat Valenciana) | ❌ No | Solo pueden pedirla empresas de industria, construcción, transporte y logística o I+D (CNAE C, D, E, F, H 49‑52 y M 72). **La actividad de CyberNova (servicios informáticos y de ciberseguridad) no está incluida.** Además, el plazo fue del 15/01 al 03/03/2026. |
| **Ayudas a la transformación digital de las pymes (IG300C)** (sede de Vigo) | IGAPE (Xunta de Galicia) | ✅ **Sí, con condiciones** | La puede pedir cualquier pyme con un **centro de trabajo en Galicia** donde se haga el proyecto, y una de sus tipologías es la **ciberseguridad**. La analizamos a continuación. |

> Haber descartado DIGITALIZA‑CV también es una conclusión útil: aunque la sede central esté en la Comunitat Valenciana, **la principal ayuda valenciana de digitalización no sirve para una empresa de servicios informáticos**. Por eso hemos buscado en las otras comunidades donde CyberNova tiene sede.

### 2.2. Ayuda seleccionada: IGAPE IG300C

| Información | Datos de la ayuda |
|---|---|
| **Nombre** | Ayudas a la transformación digital de las pymes, cofinanciadas por la UE en el marco del programa Galicia FEDER 2021‑2027 (código de procedimiento **IG300C**), convocatoria 2026‑2027. |
| **Organismo** | **IGAPE** – Instituto Gallego de Promoción Económica (Xunta de Galicia). Cofinanciada por el Fondo Europeo de Desarrollo Regional (FEDER). |
| **Beneficiarios** | **Pymes** de cualquier forma jurídica (también autónomos) con un **centro de trabajo en Galicia** donde se haga el proyecto. Quedan fuera las empresas en crisis, algunos sectores (pesca, acero, carbón, transporte, energía…) y las empresas que presten **los mismos o similares servicios** que se subvencionan. |
| **Finalidad** | Que las pymes implanten y **pongan en marcha de verdad** soluciones digitales (no vale solo hacer un estudio). Hay seis tipologías de proyecto: canales digitales con terceros, **digitalización y automatización de procesos internos**, sistemas de gestión (ERP), ASG, **ciberseguridad para la operación digital** y logística. |
| **Gastos subvencionables** | **Inversiones nuevas** materiales e inmateriales (hardware y software necesarios para el proyecto, **licencias no temporales**), **consultoría externa** con entregables definidos, hub de innovación digital (hasta 6.000 €) e informe de ingeniero/a colegiado/a (hasta 2.000 €). Las licencias y servicios en la nube (SaaS) solo como parte secundaria del proyecto. **No subvencionables:** mobiliario, equipamiento TIC básico de oficina, mantenimiento y cuotas que se repiten, formación e IVA recuperable. |
| **Importe** | Inversiones: **35 % para pequeña empresa** (25 % mediana). Consultoría externa: 50 %. Tipos de proyecto según el importe subvencionable: tipo 1 (de 12.000 a menos de 50.000 €), tipo 2 (de 50.000 a 120.000 €) y tipo 3 (más de 120.000 €). La convocatoria tiene 3.000.000 € en total. |
| **Requisitos principales** | **Efecto incentivador:** no se puede empezar el proyecto (ni firmar pedidos u ofertas) **antes de presentar la solicitud**. Pedir **3 presupuestos** de proveedores distintos para cada gasto de 15.000 € o más. Mantener la inversión **3 años en Galicia**. Se concede por **concurrencia competitiva** (se puntúan los proyectos y hace falta un mínimo de 40 puntos). Máximo dos solicitudes por pyme. |
| **Plazos (convocatoria 2026)** | Solicitud: **un mes** desde la publicación en el DOG del 10/06/2026 (ya cerrado). Ejecución: hasta el **30/06/2027**. El IGAPE ha convocado esta ayuda en 2024, 2025 y 2026, así que **contamos con que vuelva a convocarla en 2027**. |
| **Fuente** | Extracto en el DOG n.º 107 (10/06/2026) y bases reguladoras (ver [Fuentes](#5-fuentes-consultadas)). |

### 2.3. Aplicación al proyecto de CyberNova

**¿Qué parte del proyecto se podría financiar?** La **implantación en la sede de Vigo**, que es la que tiene su centro de trabajo en Galicia.

**¿En qué tipología la presentaríamos?** Aquí hay que tener cuidado. CyberNova **vende servicios de ciberseguridad**, y las bases excluyen a las empresas que presten "los mismos o similares servicios" que se subvencionan. Si pidiéramos la ayuda como "proyecto de ciberseguridad", podrían rechazarla. Por eso la presentaríamos como **digitalización y automatización de procesos internos**, porque eso es lo que hace nuestro proyecto en Vigo:

- sistema de **incidencias del SAT** con su base de datos (RF-04);
- **monitorización automática** con alertas (RF-05);
- **copias de seguridad automáticas** (RF-07);
- **directorio centralizado** de usuarios y permisos (RF-03).

**¿Qué gastos entrarían y cuáles no?**

| Gasto del proyecto en Vigo | ¿Subvencionable? | Motivo |
|---|---|---|
| Servidores del CPD dedicados a estos servicios, cortafuegos, almacenamiento para copias | ✅ Probablemente sí | Son inversiones nuevas **necesarias** para el proyecto. Habría que justificar que no son "TIC básico". |
| Licencias **perpetuas** (copias de seguridad, hipervisor, firewall) | ✅ Sí | Las bases admiten licencias no temporales. |
| Consultoría externa (p. ej., auditoría de la configuración) | ✅ Sí (50 %) | Siempre que tenga entregables definidos. |
| Ordenadores de los trabajadores, monitores, sillas | ❌ No | Son equipamiento de oficina / TIC básico. |
| Suscripciones anuales y mantenimiento | ❌ No | Son costes que se repiten. |
| **Horas de trabajo de nuestros propios técnicos** | ❌ No | La ayuda paga inversiones y servicios externos, no al personal propio. |
| Formación a la plantilla | ❌ No | Está excluida expresamente. |
| IVA | ❌ No | CyberNova lo recupera (ver 1.1). |

**Estimación orientativa del ahorro** (cifras inventadas para el ejemplo, todavía no tenemos presupuesto real): si los gastos subvencionables de Vigo fueran unos **30.000 €** (sin IVA), sería un proyecto **tipo 1** y la ayuda máxima sería **30.000 × 35 % = 10.500 €**. Es una ayuda **a fondo perdido** (no hay que devolverla), aunque tributa en el Impuesto sobre Sociedades.

**¿Cómo cambia esto nuestra planificación?** Es la consecuencia más importante. Por el **efecto incentivador**, **no podemos firmar ningún pedido para Vigo antes de pedir la ayuda**. Por eso en el Bloque 3:

1. hay una tarea específica **T16 – Presentar solicitud de ayuda IGAPE** que va **antes** de la réplica en Vigo (T31);
2. **Vigo es la última sede** en implantarse, para dar tiempo a que se publique la convocatoria de 2027;
3. en las compras (T14) se piden **3 ofertas** de proveedores, que además nos sirven para comparar precios.

**Riesgo y plan B:** si el IGAPE no publica la convocatoria de 2027 o no nos la conceden, Vigo se implanta **con fondos propios** igual que las otras sedes. El proyecto **no depende** de la ayuda: la ayuda solo reduce su coste.

---

## Bloque 3. Guion y planificación del proyecto

### 3.1. Fases del proyecto

Hemos usado la estructura orientativa, pero con **dos cambios** que tienen sentido en CyberNova:

1. **Implantación piloto en Alcoi y después réplica.** Como las 4 sedes tienen una estructura igual (A1), primero montamos y probamos todo en la **sede central** y luego lo copiamos a Barcelona, Madrid y Vigo. Si hay un error, lo arreglamos una vez y no cuatro.
2. **Las pruebas van en dos momentos:** pruebas del piloto (antes de replicar) y pruebas finales con las 4 sedes conectadas (para verificar la VPN, RF-01).

```mermaid
flowchart LR
    A[1. Análisis] --> B[2. Diseño]
    B --> C[3. Preparación]
    C --> D[4a. Implantación<br/>piloto Alcoi]
    D --> E[5a. Pruebas<br/>piloto]
    E --> F[4b. Réplica<br/>BCN · MAD · VGO]
    F --> G[5b. Pruebas finales<br/>4 sedes]
    G --> H[6. Documentación<br/>y cierre]
```

| Fase | Objetivo | Resultado al terminar |
|---|---|---|
| 1. Análisis | Cerrar qué necesita la empresa y si el proyecto es viable | A1 corregida, inventario de usuarios y equipos, esta A2 |
| 2. Diseño | Decidir **cómo** será el sistema antes de comprar nada | Hardware dimensionado, diseño del CPD, plan de VLAN e IP, servicios por MV, diseño de BD y web |
| 3. Preparación | Tener el material y el CPD listos y el equipo formado | Material comprado, CPD acondicionado, solicitud de la ayuda presentada |
| 4. Implantación | Montar y configurar | Red, servidores y servicios funcionando (primero en Alcoi y después en el resto) |
| 5. Pruebas | Comprobar que se cumplen los requisitos de la A1 | Informe de pruebas de RF-01 a RF-07 y de RNF-01 a RNF-05 |
| 6. Documentación | Dejar el sistema listo para mantenerlo y usarlo | Documentación técnica, manuales y formación |

### 3.2. Responsables

Cada tarea tiene un **responsable principal**. Ser responsable no significa hacerla solo: significa **coordinarla, comprobar que se hace y que queda documentada en el repositorio**. Hemos repartido las áreas según los módulos del ciclo para que cada integrante lleve la parte que mejor conoce.

| Código | Integrante | Área de la que es responsable |
|---|---|---|
| **R1** | *[Nombre y apellidos]* | Coordinación del proyecto, hardware y CPD, compras, ayuda y PRL |
| **R2** | *[Nombre y apellidos]* | Redes: cableado, VLAN, direccionamiento, firewall, VPN y Wi‑Fi |
| **R3** | *[Nombre y apellidos]* | Sistemas: SO, virtualización, servicios, copias y monitorización |
| **R4** | *[Nombre y apellidos]* | Base de datos, web y portal, inventario y documentación |
| **Grupo** | Todos | Tareas en las que participa todo el equipo (análisis, réplica en sedes, pruebas finales, entrega) |

> La tarea que es de "Grupo" la coordina **R1**, que es quien vigila el calendario.

**Módulos de 1.º ASIR relacionados:** FH (Fundamentos de Hardware), ISO (Implantación de Sistemas Operativos), PAR (Planificación y Administración de Redes), GBD (Gestión de Bases de Datos), LMSGI (Lenguajes de Marcas y Sistemas de Gestión de Información), IPE I (Itinerario Personal para la Empleabilidad I) y PI (Proyecto Intermodular).

### 3.3. Tareas, dependencias y temporalización

- **Duración** en **días laborables** (jornada de 8 h del responsable y su apoyo). Es una estimación: no buscamos precisión absoluta.
- **Depende de**: la tarea no puede empezar hasta que terminen las indicadas.
- Las tareas marcadas con ⚠️ forman parte del **camino crítico**: si se retrasan, se retrasa todo el proyecto.

| ID | Fase | Tarea | Responsable | Módulo relacionado | Depende de | Duración |
|---|---|---|---|---|---|---:|
| T01 ⚠️ | Análisis | Revisar la A1 y aplicar las correcciones del profesor (organización de la plantilla, requisitos medibles, nombre de la empresa) | Grupo | PI | — | 2 d |
| T02 ⚠️ | Análisis | Inventariar puestos, usuarios por departamento y servicios de cada sede | R4 | PI · FH | T01 | 2 d |
| T03 | Análisis | Estudio de viabilidad: condicionantes fiscales, laborales, PRL y ayudas (**esta A2**) | R1 | PI · IPE I | T01 | 3 d |
| T04 | Diseño | Dimensionar el hardware: servidores, almacenamiento, equipos cliente y SAI (RNF-01, RNF-04) | R1 | FH | T02 | 3 d |
| T05 | Diseño | Diseñar el CPD: rack, SAI, refrigeración, alimentación eléctrica y extinción | R1 | FH | T04 | 3 d |
| T06 | Diseño | Elegir los sistemas operativos de servidores y clientes y el hipervisor (incluye tipo de licencia, ver 1.1) | R3 | ISO | T04 | 2 d |
| T07 ⚠️ | Diseño | Diseñar la infraestructura física de red: cableado estructurado, enlace de fibra entre edificios, Wi‑Fi (RF-02) | R2 | PAR | T02 | 3 d |
| T08 ⚠️ | Diseño | Segmentación en VLAN y direccionamiento IP de las 4 sedes (RNF-02, RNF-05) | R2 | PAR | T07 | 3 d |
| T09 ⚠️ | Diseño | Diseñar el firewall, la DMZ y la VPN entre sedes (RF-01, RNF-03) | R2 | PAR | T08 | 3 d |
| T10 | Diseño | Repartir los servicios entre las 6 máquinas virtuales de cada sede | R3 | ISO | T06, T08 | 2 d |
| T11 | Diseño | Diseñar la base de datos del sistema de incidencias del SAT (modelo E/R y relacional) (RF-04) | R4 | GBD | T02 | 3 d |
| T12 | Diseño | Diseñar la web corporativa y el portal de clientes (estructura, HTML/CSS) (RF-06) | R4 | LMSGI | T02 | 3 d |
| T13 | Diseño | Diseñar la política de copias de seguridad y la monitorización (RF-05, RF-07) | R3 | ISO · PAR | T10 | 2 d |
| T14 ⚠️ | Preparación | Hacer el presupuesto y pedir **3 ofertas** a proveedores | R1 | FH · IPE I | T03, T05, T09 | 2 d |
| T15 ⚠️ | Preparación | Compra y recepción del material de Alcoi, Barcelona y Madrid (incluye espera del proveedor) | R1 | FH | T14 | 10 d |
| T16 | Preparación | Presentar la solicitud de ayuda IGAPE para la sede de Vigo (**antes** de comprar nada para Vigo) | R1 | IPE I | T14 | 2 d |
| T17 | Preparación | Formación PRL del equipo y coordinación con el instalador eléctrico | R1 | IPE I | T03 | 1 d |
| T18 ⚠️ | Preparación | Acondicionar el CPD de Alcoi: anclaje del rack, SAI y cuadro eléctrico (con el instalador externo) | R1 | FH | T15, T17 | 3 d |
| T19 ⚠️ | Implantación | Cableado y montaje de switches y puntos de acceso en Alcoi | R2 | PAR | T18 | 4 d |
| T20 ⚠️ | Implantación | Configurar VLAN, enlaces troncales y enrutamiento entre VLAN | R2 | PAR | T19 | 2 d |
| T21 | Implantación | Preparar los servidores: instalar el hipervisor en los 3 servidores físicos y crear las 6 MV | R3 | ISO | T18, T10 | 3 d |
| T22 ⚠️ | Implantación | Implantar los servicios: directorio de usuarios, DNS/DHCP, carpetas compartidas con ACL (RF-03) | R3 | ISO | T20, T21 | 4 d |
| T23 | Implantación | Configurar el firewall, la DMZ y la VPN | R2 | PAR | T20, T09 | 3 d |
| T24 ⚠️ | Implantación | Crear la base de datos y poner en marcha la aplicación de tickets del SAT | R4 | GBD | T22, T11 | 3 d |
| T25 | Implantación | Publicar la web corporativa y el portal de clientes en la DMZ con HTTPS | R4 | LMSGI | T23, T12 | 3 d |
| T26 ⚠️ | Implantación | Implantar la monitorización con alertas y las copias de seguridad automáticas | R3 | ISO · PAR | T22, T23, T13 | 3 d |
| T27 | Pruebas | Pruebas de red del piloto: conectividad, aislamiento de VLAN, velocidad entre edificios, Wi‑Fi | R2 | PAR | T23 | 2 d |
| T28 ⚠️ | Pruebas | Pruebas de servicios del piloto: permisos, tickets, alertas, HTTPS, restauración de copias, SAI y fallo de un host | R3 | Varios módulos | T24, T25, T26 | 3 d |
| T29 ⚠️ | Implantación | Réplica en **Barcelona** (repetir T18‑T26 con la configuración ya probada) | Grupo | Varios módulos | T27, T28 | 5 d |
| T30 ⚠️ | Implantación | Réplica en **Madrid** | Grupo | Varios módulos | T29 | 5 d |
| T31 ⚠️ | Implantación | Réplica en **Vigo** (comprando el material **después** de presentar la solicitud de ayuda) | Grupo | Varios módulos | T30, T16 | 5 d |
| T32 ⚠️ | Pruebas | Pruebas finales entre las 4 sedes: VPN y latencia (RF-01), escaneo desde Internet (RNF-03), comprobación de todos los requisitos | Grupo | Varios módulos | T31 | 3 d |
| T33 ⚠️ | Documentación | Documentación técnica final: esquemas, plan de IP, configuraciones, inventario y responsables de mantenimiento | R4 | PI | T32 | 3 d |
| T34 | Documentación | Manuales de usuario y formación a la plantilla | R4 | PI | T32 | 2 d |
| T35 ⚠️ | Documentación | Revisión final, entrega y presentación del proyecto | Grupo | PI | T33, T34 | 1 d |

> **Documentación continua:** además de T33, cada responsable sube a GitHub la documentación de **su tarea al terminarla** (diagramas, capturas, configuraciones). T33 solo une y revisa lo que ya existe.

### 3.4. Dependencias principales (por qué este orden)

Explicamos las dependencias más importantes para que se vea que el orden **no es una simple lista**:

| Dependencia | Explicación |
|---|---|
| T02 → T07 y T08 | Para diseñar el cableado y las VLAN hay que saber **cuántos puestos y usuarios** hay en cada edificio y departamento (por ejemplo, Alcoi tiene el doble de personal que las otras sedes). |
| T08 → T09 | No se pueden escribir las reglas del firewall ni la VPN sin saber **qué subredes** existen. |
| T06 + T08 → T10 | Para repartir los servicios en las MV hay que saber qué SO usaremos y en qué VLAN irá cada servidor. |
| T05 + T09 → T14 | No se puede pedir presupuesto hasta saber **qué** hay que comprar (servidores, SAI, switches, firewall). |
| T14 → T16 → T31 | **Condición de la ayuda:** hay que solicitarla antes de comprar nada para Vigo. |
| T15 + T17 → T18 | No se monta el CPD sin el material **ni sin la formación en PRL** del equipo. |
| T20 → T22 | Los servicios de red (DHCP, directorio) necesitan que las VLAN ya funcionen. |
| T22 → T24 | La aplicación de tickets usa los usuarios del directorio para saber quién abre y quién cierra cada incidencia. |
| T23 → T25 | La web y el portal van en la DMZ, que no existe hasta que se configura el firewall. |
| T27 + T28 → T29 | **No se replica en otras sedes hasta que el piloto haya pasado las pruebas.** |
| T31 → T32 | La VPN entre las 4 sedes (RF-01) solo se puede probar cuando están todas montadas. |

### 3.5. Temporalización (diagrama de Gantt)

Fechas **orientativas**, suponiendo que empezamos el lunes 11 de enero de 2027. Solo se cuentan días laborables y no se han descontado los festivos locales (ver 1.2). En rojo, el camino crítico.

```mermaid
gantt
    title CyberNova - Planificación del proyecto
    dateFormat  YYYY-MM-DD
    axisFormat  %d/%m
    excludes    weekends

    section 1. Análisis
    T01 Revisar A1                 :crit, t01, 2027-01-11, 2d
    T02 Inventario sedes           :crit, t02, 2027-01-13, 2d
    T03 Viabilidad (A2)            :t03, 2027-01-13, 3d

    section 2. Diseño
    T04 Dimensionar hardware       :t04, 2027-01-15, 3d
    T05 Diseño CPD                 :t05, 2027-01-20, 3d
    T06 Elegir SO e hipervisor     :t06, 2027-01-20, 2d
    T07 Red física y Wi-Fi         :crit, t07, 2027-01-15, 3d
    T08 VLAN y direccionamiento    :crit, t08, 2027-01-20, 3d
    T09 Firewall DMZ VPN           :crit, t09, 2027-01-25, 3d
    T10 Servicios en las MV        :t10, 2027-01-25, 2d
    T11 Diseño BD incidencias      :t11, 2027-01-15, 3d
    T12 Diseño web y portal        :t12, 2027-01-15, 3d
    T13 Copias y monitorización    :t13, 2027-01-27, 2d

    section 3. Preparación
    T14 Presupuesto y 3 ofertas    :crit, t14, 2027-01-28, 2d
    T15 Compra y recepción         :crit, t15, 2027-02-01, 10d
    T16 Solicitud ayuda IGAPE      :t16, 2027-02-01, 2d
    T17 Formación PRL              :t17, 2027-01-18, 1d
    T18 Acondicionar CPD Alcoi     :crit, t18, 2027-02-15, 3d

    section 4a. Implantación Alcoi
    T19 Cableado y montaje red     :crit, t19, 2027-02-18, 4d
    T20 VLAN y troncales           :crit, t20, 2027-02-24, 2d
    T21 Hipervisor y 6 MV          :t21, 2027-02-18, 3d
    T22 Directorio DNS DHCP ACL    :crit, t22, 2027-02-26, 4d
    T23 Firewall DMZ VPN           :t23, 2027-02-26, 3d
    T24 BD y app de tickets        :crit, t24, 2027-03-04, 3d
    T25 Web y portal en DMZ        :t25, 2027-03-03, 3d
    T26 Monitorización y copias    :crit, t26, 2027-03-04, 3d

    section 5a. Pruebas piloto
    T27 Pruebas de red             :t27, 2027-03-03, 2d
    T28 Pruebas de servicios       :crit, t28, 2027-03-09, 3d

    section 4b. Réplica
    T29 Barcelona                  :crit, t29, 2027-03-12, 5d
    T30 Madrid                     :crit, t30, 2027-03-19, 5d
    T31 Vigo                       :crit, t31, 2027-03-26, 5d

    section 5b y 6. Pruebas y cierre
    T32 Pruebas finales 4 sedes    :crit, t32, 2027-04-02, 3d
    T33 Documentación técnica      :crit, t33, 2027-04-07, 3d
    T34 Manuales y formación       :t34, 2027-04-07, 2d
    T35 Entrega y presentación     :milestone, crit, t35, 2027-04-12, 0d
```

**Resumen de la temporalización:**

| Fase | Días laborables (aprox.) | Fechas orientativas |
|---|---:|---|
| 1. Análisis | 5 | 11/01 – 15/01/2027 |
| 2. Diseño | 10 | 15/01 – 28/01/2027 |
| 3. Preparación | 13 (10 de espera del proveedor) | 28/01 – 17/02/2027 |
| 4a + 5a. Implantación y pruebas del piloto (Alcoi) | 17 | 18/02 – 11/03/2027 |
| 4b. Réplica en Barcelona, Madrid y Vigo | 15 | 12/03 – 01/04/2027 |
| 5b + 6. Pruebas finales y documentación | 7 | 02/04 – 12/04/2027 |
| **Total del proyecto** | **66 días laborables (~3 meses)** | **11/01 – 12/04/2027** |

**Camino crítico:** T01 → T02 → T07 → T08 → T09 → T14 → T15 → T18 → T19 → T20 → T22 → T24/T26 → T28 → T29 → T30 → T31 → T32 → T33 → T35.

Conclusiones de la planificación:

- La tarea más larga es la **compra (T15, 10 días)** y no depende de nosotros. Mientras llega el material, el equipo puede adelantar las tareas que tienen margen (diseño de BD y web, T11 y T12).
- Las tareas de **redes** están casi todas en el camino crítico: R2 tiene mucha carga. Si se retrasa, R3 puede ayudarle con la configuración de los switches.
- Hacer las sedes **una detrás de otra** alarga el proyecto, pero permite que el **mismo equipo**, que ya tiene experiencia del piloto, haga las tres réplicas. Si hubiera prisa, Barcelona y Madrid se podrían hacer a la vez dividiendo al grupo.
- **Vigo es la última** a propósito, para cumplir la condición de la ayuda IGAPE (Bloque 2). Si la convocatoria de 2027 se publica más tarde, solo se retrasa Vigo, no el resto.

> **Nota sobre el curso:** esta planificación es la del **proyecto real** de CyberNova. En clase, la fase de implantación la haremos en un **entorno simulado** (máquinas virtuales y simulador de red) con la misma estructura y el mismo orden de tareas.

### 3.6. Relación de las pruebas con los requisitos de la A1

Así comprobamos que la planificación cubre **todos** los requisitos que definimos:

| Requisito A1 | Se diseña en | Se implanta en | Se prueba en |
|---|---|---|---|
| RF-01 VPN cifrada entre sedes, < 50 ms | T09 | T23 | T32 |
| RF-02 Enlace ≥ 1 Gbps entre edificios y Wi‑Fi Enterprise | T07 | T19 | T27 |
| RF-03 Directorio y ACL por departamento | T10 | T22 | T28 |
| RF-04 Sistema de tickets del SAT | T11 | T24 | T28 |
| RF-05 Monitorización y alertas < 2 min | T13 | T26 | T28 |
| RF-06 Web HTTPS TLS 1.3 y portal con bloqueo | T12 | T25 | T28 |
| RF-07 Copias diarias y semanales, RTO < 2 h | T13 | T26 | T28 |
| RNF-01 6 MV sobre 3 hosts, carga ≤ 50 % | T04, T10 | T21 | T28 |
| RNF-02 VLAN por departamento | T08 | T20 | T27 |
| RNF-03 Firewall con denegación por defecto | T09 | T23 | T32 |
| RNF-04 SAI ≥ 30 min y alta disponibilidad | T04, T05 | T18, T21 | T28 |
| RNF-05 Crecimiento hasta 45 empleados | T04, T08 | T19, T20 | T32 |

### 3.7. Estado actual del proyecto (seguimiento)

| Estado | Tareas |
|---|---|
| ✅ Completadas | **T01** (A1 entregada; quedan pendientes las correcciones de la revisión) · **T03** (este documento) |
| 🔄 En curso | **T02** Inventario de puestos y usuarios por sede |
| ⏭️ Siguientes | **T07** Diseño de la red física y **T04** Dimensionado de hardware (pueden hacerse a la vez al terminar T02); después **T08** VLAN y direccionamiento |

---

## 4. Conclusión: ¿es viable el proyecto?

**Sí, el proyecto es viable**, con estas condiciones:

1. **Fiscal:** presupuestar sin IVA pero prever que el IVA se adelanta; llevar un inventario de activos para amortizarlos; preferir software libre o licencias perpetuas para que el coste anual no crezca; elegir un programa de facturación preparado para Verifactu.
2. **Laboral:** el personal propio tiene los perfiles necesarios, pero la **instalación eléctrica tiene que hacerla una empresa autorizada**; hay que organizar guardias, registrar la jornada, firmar compromisos de confidencialidad y formar a la plantilla.
3. **PRL:** los riesgos más importantes son el **eléctrico**, el **manejo de cargas** (servidores, SAI, rack) y las **caídas** durante el cableado. Todos tienen medidas preventivas y se ha añadido una tarea de formación (T17) antes de empezar a montar.
4. **Ayudas:** la ayuda valenciana no sirve para nuestra actividad, pero la **ayuda IG300C del IGAPE** podría financiar alrededor del 35 % de las inversiones subvencionables de la **sede de Vigo**. Esto obliga a pedirla **antes de comprar** y por eso Vigo es la última sede.
5. **Planificación:** el proyecto completo dura unos **66 días laborables (unos 3 meses)**, con un **piloto en Alcoi** antes de replicar en el resto de sedes y con un responsable para cada tarea.

---

## 5. Fuentes consultadas

Fuentes oficiales (consultadas en diciembre de 2026):

**Ayudas**
- IGAPE – Extracto de la convocatoria IG300C 2026‑2027, DOG n.º 107 (10/06/2026): <https://www.xunta.gal/dog/Publicados/2026/20260610/AnuncioO92-220526-0002_es.html>
- IGAPE – Bases reguladoras IG300C 2026‑2027 (DOG 10/06/2026): <https://www.xunta.gal/dog/Publicados/2026/20260610/AnuncioO92-220526-0001_es.html>
- IGAPE – Infografía de la ayuda IG300C 2026: <https://igape.gal/images/07-axudas/Infografias/2026/IG300C_TRANS_DIXITAL.pdf>
- IVACE – Extracto DIGITALIZA‑CV 2026, DOGV n.º 10269 (26/12/2025): <https://dogv.gva.es/datos/2025/12/26/pdf/2025_52246_es.pdf>
- IVACE – Resolución completa DIGITALIZA‑CV (CNAE admitidos y costes), DOGV 26/12/2025: <https://dogv.gva.es/datos/2025/12/26/pdf/2025_52080_va.pdf>
- España Digital – Programa Kit Digital (cierre de solicitudes): <https://espanadigital.gob.es/lineas-de-actuacion/programa-kit-digital>
- BOE – Modificación de la convocatoria Kit Consulting (formalización hasta 31/05/2026): <https://boe.es/boe/dias/2026/04/16/pdfs/BOE-B-2026-11759.pdf>

**Fiscal**
- Ministerio de Hacienda – Nota informativa sobre el aplazamiento de Verifactu a octubre de 2028: <https://www.hacienda.gob.es/sgt/gabsehacienda/nota-informativa-verifactu.pdf>
- Ley 27/2014, del Impuesto sobre Sociedades (art. 12, tabla de amortización, y art. 103, empresas de reducida dimensión): <https://www.boe.es/buscar/act.php?id=BOE-A-2014-12328>
- Ley 37/1992, del IVA: <https://www.boe.es/buscar/act.php?id=BOE-A-1992-28740>

**Laboral**
- XIX Convenio colectivo estatal de empresas de consultoría, tecnologías de la información y estudios de mercado y de la opinión pública (BOE 16/04/2025): <https://www.boe.es/boe/dias/2025/04/16/pdfs/BOE-A-2025-7766.pdf>
- Estatuto de los Trabajadores (RDL 2/2015): <https://www.boe.es/buscar/act.php?id=BOE-A-2015-11430>
- Ley 10/2021, de trabajo a distancia: <https://www.boe.es/buscar/act.php?id=BOE-A-2021-11472>

**Prevención de riesgos laborales**
- Ley 31/1995, de Prevención de Riesgos Laborales: <https://www.boe.es/buscar/act.php?id=BOE-A-1995-24292>
- RD 614/2001 (riesgo eléctrico), RD 487/1997 (manipulación de cargas), RD 488/1997 (pantallas de visualización), RD 486/1997 (lugares de trabajo), RD 773/1997 (EPI) y RD 171/2004 (coordinación de actividades empresariales). Guías técnicas del INSST: <https://www.insst.es/>

> Las fechas y condiciones de las ayudas y de Verifactu cambian a menudo. Antes de la entrega final se volverán a comprobar en estas mismas fuentes.
