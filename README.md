# Calculadora de iniciativas · VPN, TIR y payback

Herramienta para presentar una iniciativa a la dirección y saber en un vistazo si conviene. Viene cargada con el caso ficticio **«Automatizar reportes con IA»**.

## Cómo se abre

1. Abre la carpeta `calculadora-iniciativas`.
2. Haz doble clic en `index.html`. Se abre en tu navegador (Chrome, Edge, Firefox o Safari).

No hay que instalar nada ni tener internet. Los cálculos se hacen en tu computadora y no se envía ningún dato.

## Qué hace

| Parte | Qué ves |
|---|---|
| **Supuestos** (izquierda) | Inversión inicial, tasa de descuento (0% a 30%), horizonte (1 a 10 años) y el flujo neto de cada año. Todo se recalcula al momento. |
| **Dictamen** | Semáforo verde, amarillo o rojo, con el texto de la decisión y la regla que se cumplió. |
| **Indicadores** | VPN, TIR y payback, cada uno con una frase que explica qué significa. El payback descontado aparece como dato extra. |
| **Sensibilidad** | Los tres escenarios (flujos −20%, base, +20%) con su VPN, TIR y payback, y una pregunta para la dirección. |
| **Cómo verifico los cálculos** | La tabla año por año y las fórmulas de Excel con los valores que deben salir. |

El botón **«Volver a los valores del caso»** regresa todo a los datos originales.

## Copiar para mi consultor

Debajo de los indicadores está el botón oscuro **«Copiar para mi consultor»**. Al presionarlo:

1. Arma un texto con la **instrucción del consultor**, los **supuestos** que tienes en pantalla, los **resultados** (VPN, TIR, payback simple y descontado, semáforo y la regla que se cumplió) y la **sensibilidad** de −20% y +20%.
2. Lo copia al portapapeles y muestra el aviso **«Copiado, pégalo en Claude»**.
3. Abre una conversación nueva en Claude y pega con Ctrl+V (Cmd+V en Mac).

Si el navegador no deja copiar en automático, aparece una caja con el texto ya seleccionado: solo presiona Ctrl+C.

## Consultor estratégico (respuesta dentro de la app)

El panel **«Consultor estratégico»**, debajo de la sensibilidad, le pide el análisis directamente a Claude y muestra la respuesta en la misma pantalla.

1. Pega tu clave de API de Claude en el campo **«Clave de API de Claude»**. El campo oculta lo que escribes.
2. Presiona **«Pedir análisis»**. La app envía la instrucción del consultor más los supuestos y resultados que tienes en pantalla.
3. La respuesta aparece en el panel. Si después cambias algún supuesto, un aviso te recuerda pedir un análisis nuevo.

Necesitas internet para esta parte; el resto de la calculadora funciona sin conexión. Cada análisis consume saldo de la cuenta dueña de la clave.

**Cambiar el modelo:** al inicio de `index.html`, dentro de `<head>`, está la constante `MODELO_CONSULTOR` (por defecto `claude-opus-5-5`). Puedes poner `claude-sonnet-5-5` si quieres respuestas más rápidas y baratas.

**Si algo falla**, el panel dice el motivo en lugar de la respuesta: falta la clave, clave inválida (401), sin saldo (402), sin permiso (403), modelo inexistente (404), límite de uso (429), servicio saturado (500/529), sin conexión o tiempo agotado (2 minutos). Cuando la API manda un mensaje, también se muestra.

**Respaldo automático:** la solicitud pide que, si el modelo declina por un filtro de seguridad, la API responda con un modelo de respaldo. Si tu cuenta no tiene esa función, la app repite la solicitud sin ella, sin que tengas que hacer nada.

La clave de API y su manejo se explican en la sección **[Seguridad](#seguridad)**.

**Cambiar la instrucción del consultor:** abre `index.html` con el Bloc de notas o VS Code y busca `INSTRUCCION_CONSULTOR`. Reemplaza el texto que está entre las comillas invertidas (`` ` ``). Puede ocupar varias líneas; solo evita escribir otra comilla invertida dentro. Guarda y recarga la página.

## Seguridad

**La clave de API nunca se guarda en archivos.** No está escrita en `index.html`, en este README ni en ningún otro archivo de la carpeta, y la app no la escribe en tu disco. La pegas cada vez que abres la app y queda solo en el `sessionStorage` de esa pestaña, que el navegador borra al cerrarla.

### Cómo se maneja la clave

- **Dónde vive:** solo en el `sessionStorage` de la pestaña donde la pegaste. Se borra sola al cerrar esa pestaña, y también con el botón **«Borrar clave»**. No se guarda en `localStorage`, en cookies, en archivos, en el código ni en este README.
- **A dónde viaja:** únicamente a `https://api.anthropic.com`, en el encabezado `x-api-key` de cada solicitud. La app no carga scripts de terceros ni la envía a ningún otro sitio.
- **Por qué hay un encabezado «peligroso»:** para que el navegador pueda llamar a la API sin un servidor intermedio, la solicitud lleva `anthropic-dangerous-direct-browser-access: true`. Anthropic lo nombra así para recordar que la clave queda al alcance de quien use esa computadora y ese navegador. Por eso:
  - Usa una clave **personal, con límite de gasto bajo**, solo para esta demostración, y revócala en la consola de Claude al terminar la clase.
  - No uses esta app en una computadora compartida sin presionar «Borrar clave» al final.
  - No publiques la app en internet con una clave escrita en el código. Para un uso real, la llamada debe pasar por un servidor propio que guarde la clave.
- **Datos:** envía solo los supuestos y resultados ficticios de la pantalla. No pegues datos reales de clientes.

### Qué excluye el `.gitignore`

Si subes este proyecto a git (GitHub, GitLab, Azure DevOps), el archivo `.gitignore` evita que se suban por accidente:

| Patrón | Qué protege |
|---|---|
| `.env`, `.env.*` | Archivos de variables de entorno donde alguien podría poner una clave. Se permite `.env.example`, que sirve de plantilla sin valores reales. |
| `*.key`, `*.pem` | Llaves privadas y certificados. |
| `datos/`, `datos-reales/`, `data/`, `privado/`, `confidencial/`, `*_real/` y variantes | Cualquier carpeta con datos reales de clientes o del banco, en cualquier nivel del proyecto. |

**Reglas para el equipo:**

- **Si necesitas guardar datos reales,** ponlos en una carpeta `datos-reales/` dentro del proyecto. Git la ignora, así que no se publica.
- **No pegues una clave dentro de `index.html`** para «no tener que escribirla cada vez». El `.gitignore` no protege eso: el archivo `index.html` sí se sube.
- **Si una clave llega a git,** aunque la borres después sigue en el historial. Revócala de inmediato en la consola de Claude y crea una nueva.
- **Antes de cada commit,** revisa con `git status` qué archivos vas a subir.

## Valores del caso

| Concepto | Valor |
|---|---|
| Inversión inicial | $600,000 |
| Tasa de descuento | 12% |
| Horizonte | 5 años |

| Año | Flujo neto |
|---|---|
| 1 | $150,000 |
| 2 | $280,000 |
| 3 | $320,000 |
| 4 | $320,000 |
| 5 | $320,000 |

## Resultados esperados con esos valores

| Escenario | VPN | TIR | Payback | Payback descontado |
|---|---|---|---|---|
| Flujos −20% | $175,883.93 | 22.01% | 3.00 años | 3.81 años |
| **Base** | **$369,854.92** | **31.90%** | **2.53 años** | **3.07 años** |
| Flujos +20% | $563,825.90 | 40.97% | 2.22 años | 2.63 años |

**Semáforo: VERDE.** El VPN es positivo, la TIR (31.9%) supera la tasa (12%) y con flujos 20% menores el VPN sigue positivo ($175,884).

---

## Cómo verifico los cálculos

Puedes comprobar cada cifra por tres caminos: a mano, en Excel o dentro de la propia app.

### 1. VPN (valor presente neto)

**Idea:** un peso de dentro de un año vale menos que un peso hoy. Cada flujo se «trae a hoy» dividiéndolo entre (1 + tasa) elevado al número de año. Luego se suman y se resta la inversión.

```
VPN = −Inversión + Flujo₁/(1.12)¹ + Flujo₂/(1.12)² + … + Flujo₅/(1.12)⁵
```

| Año | Flujo | Factor 1 ÷ 1.12^año | Valor presente |
|---|---|---|---|
| 1 | $150,000 | 0.892857 | $133,928.57 |
| 2 | $280,000 | 0.797194 | $223,214.29 |
| 3 | $320,000 | 0.711780 | $227,769.68 |
| 4 | $320,000 | 0.635518 | $203,365.79 |
| 5 | $320,000 | 0.567427 | $181,576.59 |
| | | **Suma** | **$969,854.92** |

VPN = $969,854.92 − $600,000 = **$369,854.92**

### 2. TIR (tasa interna de retorno)

**Idea:** es la tasa a la que el VPN queda exactamente en cero. Si la TIR es mayor que la tasa de descuento, la iniciativa rinde más de lo que pide la dirección.

**Prueba rápida en la app:** mueve la tasa de descuento a 32%. El VPN debe quedar muy cerca de cero y ligeramente negativo (porque 32% está apenas arriba de 31.90%). A 31.5% debe salir ligeramente positivo.

La app encuentra la TIR probando tasas cada vez más cercanas hasta que el VPN da cero (método de bisección, 200 vueltas, error menor a un centavo).

### 3. Payback (periodo de recuperación)

**Idea:** cuántos años tardan los flujos en sumar lo que se invirtió.

| Año | Flujo | Acumulado |
|---|---|---|
| 0 | −$600,000 | −$600,000 |
| 1 | $150,000 | −$450,000 |
| 2 | $280,000 | −$170,000 |
| 3 | $320,000 | +$150,000 ← aquí cruza a positivo |

Al terminar el año 2 faltan $170,000. El año 3 aporta $320,000, así que se recupera en 170,000 ÷ 320,000 = 0.53 del año.

Payback = 2 + 0.53 = **2.53 años** (la app lo redondea a 2.5).

El **payback descontado** hace lo mismo con la columna de valor presente en lugar del flujo original: 3.07 años.

### 4. En Excel

1. En `B1` escribe la inversión en negativo: `-600000`.
2. En `B2:B6` escribe los flujos de los años 1 a 5.
3. En `D1` escribe la tasa: `12%`.

| Qué | Excel en español | Excel en inglés | Debe dar |
|---|---|---|---|
| VPN | `=VNA(D1,B2:B6)+B1` | `=NPV(D1,B2:B6)+B1` | 369,854.92 |
| TIR | `=TIR(B1:B6)` | `=IRR(B1:B6)` | 31.90% |
| Factor año 1 | `=1/(1+$D$1)^1` | igual | 0.892857 |

> **Ojo con VNA/NPV:** Excel descuenta desde el año 1, por eso la inversión (año 0) se suma aparte y no va dentro del rango.
> Si tu Excel usa punto y coma como separador, escribe `=VNA(D1;B2:B6)+B1`.

Para la sensibilidad, multiplica los flujos por 0.8 o por 1.2 en otra columna y repite las fórmulas.

La sección **«Cómo verifico los cálculos»** de la app genera estas mismas fórmulas con los valores que tengas en pantalla, para que compruebes cualquier escenario que armes.

---

## Reglas del semáforo

Se revisan en este orden:

1. **ROJO:** el VPN es cero o negativo.
2. **AMARILLO:** el VPN es positivo, pero con flujos 20% menores se vuelve negativo.
3. **VERDE:** el VPN es positivo, la TIR supera la tasa de descuento y el escenario −20% sigue con VPN positivo.

**Decisiones que tomé donde la instrucción no era explícita (revísalas):**

- **VPN exactamente cero → rojo.** La instrucción decía «rojo si es negativo»; un VPN de cero no crea valor, así que lo puse en rojo.
- **El amarillo gana sobre el verde.** Si el VPN es positivo y la TIR supera la tasa, pero la caída de 20% lo vuelve negativo, se cumplen las dos reglas; elegí amarillo porque es la señal más prudente.
- **VPN positivo con TIR que no supera la tasa → amarillo.** Con flujos normales (inversión al inicio y luego ahorros) esto no puede pasar. Solo ocurre con flujos negativos a mitad del horizonte, donde la TIR deja de ser confiable.

Ejemplos para probarlo con los valores del caso: tasa de 30% da **amarillo** (VPN $24,944; con −20% baja a −$100,044). Horizonte de 3 años da **rojo** (VPN −$15,087).

## Otras decisiones

- **Al aumentar el horizonte**, el nuevo año arranca con el flujo del año anterior. Cámbialo si no aplica.
- **Payback** se muestra en años con un decimal e interpolado dentro del año (supone que el flujo llega parejo durante el año).
- **Sensibilidad:** el ±20% se aplica a todos los flujos anuales; la inversión y la tasa no se mueven.

## Diseño

Sigue el sistema **Banca- Rojo** (`DESIGN.md`): Arial, rojo `#C8102E` como único acento, esquinas rectas, sin sombras, títulos que dicen la idea y estados con texto e ícono además de color.

**Excepción deliberada:** el semáforo usa verde (`#15803D`) y amarillo (`#EAB308`), que no están en la paleta. Lo pidió la instrucción y un semáforo sin esos colores se entiende peor. Solo aparecen en las luces y en la pastilla del dictamen, y siempre van con texto («VERDE · AVANZAR») e ícono. Si la regla de «un solo acento» es estricta, se pueden cambiar por `tinta` y `superficie` en dos líneas del CSS (`--semaforo-verde` y `--semaforo-amarillo`).

## Archivos

```
calculadora-iniciativas/
├── index.html   ← la calculadora (HTML, CSS y JavaScript en un solo archivo)
├── README.md    ← este documento
└── .gitignore   ← lo que git no debe subir (claves y datos reales)
```

*Iniciativa y cifras ficticias, con fines didácticos.*
