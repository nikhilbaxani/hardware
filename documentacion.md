# Downfall (CVE-2022-40982) — Memoria técnica

> **Sobre este documento.** Está organizado siguiendo el esquema de la memoria de
> TFG de la ETSI Informática (UMA): Introducción, Descripción, Mitigaciones,
> Resultados, Conclusiones y Anexos. Para pasarlo a la plantilla LaTeX, cada
> sección de primer nivel (`##`) se corresponde con un capítulo. Las citas `[n]`
> remiten a la bibliografía del final (formato IEEE).

| Campo | Valor |
| --- | --- |
| **Nombre** | Downfall |
| **Técnicas** | Gather Data Sampling (GDS) y Gather Value Injection (GVI) |
| **Identificador** | CVE-2022-40982 [1] |
| **Aviso del fabricante** | INTEL-SA-00828 [4] |
| **Severidad** | CVSS 6.5 (Media) [1][4] |
| **Descubridor** | Daniel Moghimi (Google) [2][3] |
| **Publicación** | USENIX Security 2023 y Black Hat USA 2023 [2][3] |
| **Notificación a Intel** | 24 de agosto de 2022 [2] |
| **Divulgación pública** | 8–11 de agosto de 2023 (embargo de casi un año) [2] |
| **Afectados** | Intel Core 6.ª (Skylake) a 11.ª gen (Tiger/Rocket Lake) y Xeon derivados [2][5] |
| **No afectados** | Alder Lake y posteriores; no figuran AMD ni ARM [2][5] |
| **Familia** | Ejecución transitoria / muestreo microarquitectónico |

---

## 1. Introducción

**Downfall** es una vulnerabilidad de ejecución transitoria presentada por Daniel
Moghimi en el 32.º USENIX Security Symposium (2023) [2][3]. Afecta a los
procesadores Intel Core de la 6.ª a la 11.ª generación y a los Xeon derivados de
esas microarquitecturas [2][5]. El fallo reside en la instrucción vectorial
`gather` (AVX2/AVX-512): durante la ejecución especulativa, `gather` reenvía
**datos residuales del fichero de registros vectoriales (VRF) y de los buffers
SIMD internos** a instrucciones dependientes, en lugar de los datos que debería
cargar [2][4][9]. Un atacante local sin privilegios, que comparta el mismo núcleo
físico que la víctima, puede capturar esos datos residuales mediante un canal
lateral de caché (Flush+Reload) y reconstruir secretos ajenos: contraseñas, claves
de cifrado o datos de otros procesos [2][10].

El autor demostró la extracción de **claves AES de 128 y 256 bits de OpenSSL en
segundos**, el espionaje de caracteres y la fuga de datos a través de fronteras de
aislamiento que se consideraban sólidas: entre procesos, entre usuario y kernel,
entre máquinas virtuales e incluso desde enclaves Intel SGX [2][3]. Construir el
ataque de principio a fin le llevó **unas dos semanas**, y solo requiere compartir
el núcleo físico, algo habitual con multitarea apropiativa y SMT [2].

Intel publicó una actualización de **microcódigo** (INTEL-SA-00828) en agosto de
2023 que bloquea el reenvío transitorio de `gather`; la contrapartida es una
pérdida de rendimiento de **hasta el 50 %** en cargas intensivas en esa
instrucción, según cifras que Intel comunicó a sus socios [2][7], con mediciones
independientes de hasta ~39 % en ciertas pruebas [7][8].

> **Severidad CVSS 6.5 (Media).** La puntuación es moderada porque exige ejecución
> local y porque el atacante *muestrea* (no elige qué dato lee); sin embargo, el
> impacto real es alto por la ubicuidad del hardware y por la posibilidad de
> extraer claves criptográficas completas [1][2].

### 1.1 Relevancia

El propio autor sitúa Downfall como la tercera entrega de una saga de fugas
especulativas: **Meltdown** (2018), **Fallout/MDS** (2019) y **Downfall** (2023),
y afirma que *«en esta trilogía, Downfall vuelve a derrotar todas las mitigaciones
anteriores»* [2]. Su alcance es amplio por dos motivos: según Moghimi, el hardware
afectado lleva en el mercado **al menos nueve años** (los procesadores existen
desde 2014), e Intel supera el **70 % del mercado de servidores** [2].

---

## 2. Descripción

### 2.1 Contexto: ejecución especulativa y canales laterales

Los procesadores Intel modernos combinan **ejecución fuera de orden** y
**ejecución especulativa**. Ante una instrucción de alta latencia (p. ej., un
acceso a memoria que falla en caché), en lugar de detener el *pipeline* la CPU
anticipa un camino probable y sigue:

- **Si la predicción acierta**, se gana rendimiento.
- **Si la predicción falla**, los resultados especulativos se descartan a nivel
  **arquitectónico** (no son visibles para el programa), pero los **efectos
  secundarios en estructuras microarquitectónicas compartidas** (cachés, buffers,
  predictores) **persisten**.

Esa divergencia entre el **estado arquitectónico** (lo que el programa ve) y el
**estado microarquitectónico** (lo que ocurre dentro del silicio) es el fundamento
de Spectre, Meltdown y de los ataques de muestreo de datos microarquitectónicos
(MDS): RIDL, Fallout, ZombieLoad y, ahora, Downfall [2].

El breve intervalo entre que se ejecutan instrucciones especulativas y que la CPU
descubre que debe descartarlas se llama **ventana transitoria**. Durante ella, un
atacante puede hacer que una instrucción dependiente deje una "huella" en la caché
en función de un dato secreto; aunque el resultado se descarte, la huella permanece
y puede leerse después midiendo tiempos de acceso.

### 2.2 Canal lateral: Flush+Reload

**Flush+Reload** convierte un estado microarquitectónico en información legible:

1. **Flush.** El atacante expulsa de la caché (con `clflush`) las 256 líneas de un
   buffer de sondeo, una por cada posible valor de un byte.
2. **Transmisión.** El código transitorio usa el byte secreto como índice y accede
   a `buffer[secreto × stride]`, cargando esa línea en caché.
3. **Reload.** El atacante recorre las 256 líneas midiendo el tiempo de acceso. La
   única que responde por debajo del **umbral de acierto** (cache hit) es la del
   valor secreto, de modo que el byte se infiere sin leerlo directamente.

El *stride* (típicamente 4 KiB, una página) separa las líneas para que el
*prefetcher* no contamine la medida. El umbral de tiempo se calibra al arrancar.

### 2.3 La instrucción `gather` y el origen del fallo

Desde la microarquitectura Haswell, x86-64 incluye la instrucción **`VPGATHER`**
(AVX2 y AVX-512), que carga **elementos dispersos** de memoria en un registro
vectorial a partir de un vector de índices. Su implementación en hardware es
compleja: el procesador descompone `gather` en múltiples **micro-operaciones** que
interactúan con la memoria y con el **VRF** a través de **buffers intermedios**.

Es en esa gestión interna donde nace Downfall: bajo ciertas optimizaciones, el
reenvío especulativo entrega **valores residuales de usos anteriores** de esos
registros/buffers —posiblemente de **otro hilo hermano (SMT)** o de un contexto
anterior— en lugar de los datos legítimos [2][4][9].

> **Idea clave.** El atacante no necesita que la víctima ejecute `gather`. Basta
> con que los datos de la víctima **pasen por los buffers SIMD**, lo que ocurre con
> operaciones comunes: lecturas vectoriales, cifrado **AES-NI** o copias de memoria
> con `REP MOV` (la base de `memcpy`) [2][9].

### 2.4 Gather Data Sampling (GDS) paso a paso

**GDS** es la técnica que corresponde al CVE-2022-40982. La secuencia es:

1. **Preparación de la ventana transitoria.** El atacante provoca condiciones que
   retrasan la resolución de instrucciones previas (p. ej., una dirección que
   falla), alargando la ventana especulativa.
2. **Ejecución de `gather`.** Bajo esas condiciones, `gather` reenvía
   transitoriamente **un valor residual** del VRF/buffers SIMD en vez del dato
   correcto.
3. **Codificación del valor.** Una instrucción dependiente usa ese valor residual
   como **índice** sobre un buffer de sondeo, dejando una huella en una línea de
   caché concreta.
4. **Recuperación por tiempos (Flush+Reload).** El atacante identifica qué línea
   responde rápido e infiere el byte filtrado.

Descartar los resultados de la ejecución transitoria **no borra** el efecto sobre
la caché.

**Naturaleza de muestreo.** GDS no permite "leer la dirección X y obtener su
contenido": es un ataque **puramente de muestreo** [9]. El atacante obtiene
**muestras** de datos residuales cuya utilidad depende de la actividad de la
víctima, así que debe **repetir** el ataque muchas veces y **votar** el byte
dominante en cada posición hasta reconstruir un secreto (p. ej., una clave).

```
   VÍCTIMA (hilo hermano)                     ATACANTE (mismo núcleo físico)
 ┌───────────────────────┐                 ┌───────────────────────────────┐
 │  AES-NI / memcpy /     │   datos pasan   │ 1. flush del buffer de sondeo │
 │  carga vectorial       │──por buffers───▶│ 2. abre ventana transitoria   │
 │                        │     SIMD        │ 3. gather  -> valor RESIDUAL  │
 └───────────────────────┘      │          │ 4. codifica byte en caché     │
                                 ▼          │ 5. Flush+Reload -> byte        │
                    [ VRF / buffers SIMD compartidos ]   repetir x N muestras │
                                            └───────────────────────────────┘
```

### 2.5 Gather Value Injection (GVI)

Junto a GDS, Moghimi nombra una segunda técnica, **Gather Value Injection
(GVI)** [2]. Las fuentes públicas (la web oficial y el resumen de la charla) la
**mencionan pero no detallan su mecanismo**; por tanto, lo que sigue es una
interpretación por analogía, no un dato confirmado. GVI combinaría la fuga de
`gather` con la idea de **inyección** del ataque **LVI (Load Value Injection)**:
en lugar de limitarse a *muestrear*, el atacante induciría a la víctima a consumir
transitoriamente un valor controlado/residual, forzando fugas más dirigidas. En
cualquier caso, GDS es la técnica central del CVE y la que se demuestra para robar
claves, y la misma raíz (el reenvío defectuoso de `gather`) sustenta ambas; la
mitigación de microcódigo neutraliza las dos [2][4].

### 2.6 Procesadores afectados y no afectados

**Afectados.** Procesadores Intel que implementan `gather` (AVX2/AVX-512) con el
reenvío especulativo defectuoso desde el VRF [2][5]:

- **Intel Core 6.ª gen (Skylake)** hasta **11.ª gen (Tiger Lake y Rocket Lake)**.
- Familias **Xeon** derivadas: **Skylake-SP, Cascade Lake, Ice Lake-SP**, muy
  desplegadas en servidores y nube pública.

**No afectados** [2][5]:

- Microarquitecturas **posteriores**: **Alder Lake (12.ª) y siguientes**, que
  rediseñaron el hardware responsable.
- **AMD** y **ARM**: no figuran como afectados en el aviso de Intel [4], que es un
  fallo de implementación de Intel. La web oficial **no detalla** por qué otros
  fabricantes no se ven afectados; una explicación plausible —no confirmada por las
  fuentes— es que su implementación de `gather` no reutiliza el VRF del mismo modo.
- Procesadores **Atom/Celeron** que no implementan AVX2.

> **Alcance real.** Intel supera el **70 % del mercado de servidores** [2]. En la
> práctica, los grandes proveedores de nube pública operaron durante años con
> flotas Skylake-SP / Cascade Lake / Ice Lake-SP vulnerables hasta el parche
> coordinado de agosto de 2023.

El listado completo está en el aviso **INTEL-SA-00828** [4] y en la tabla
consolidada de productos afectados de Intel [5].

### 2.7 Modelo de amenaza y escenarios demostrados

**Supuestos del atacante** [2][9]:

- Atacante **local**, **sin privilegios**, que ejecuta **código nativo** en el
  **mismo núcleo físico** que la víctima.
- Dos variantes: concurrencia en **hilos hermanos (SMT)** o **alternancia** en el
  mismo hilo por cambios de contexto.
- No necesita ninguna vulnerabilidad de software en la víctima ni elige el dato
  (es muestreo). La víctima **no** necesita usar `gather`.

**Escenarios demostrados** [2][3]:

| Frontera cruzada | Demostración |
| --- | --- |
| **Entre procesos** | Espionaje de caracteres imprimibles de otro proceso |
| **Entre usuarios** | Robo de **claves AES de 128/256 bits** de OpenSSL en segundos |
| **Entre máquinas virtuales** | Extracción de claves entre VMs del mismo host |
| **Usuario → kernel** | Fuga de datos del kernel de Linux |
| **Enclaves Intel SGX** | Fuga desde el enclave (el SO hostil es el modelo propio de SGX) |

**Fuera de alcance:** ataques puramente **remotos** (siempre hace falta código del
atacante en la máquina). La explotación **desde un navegador web** es, según el
autor, **posible en teoría pero no se ha demostrado**: requiere investigación e
ingeniería adicionales [2].

### 2.8 Anatomía del exploit (código comentado)

> **Procedencia del código.** Los fragmentos siguientes proceden del demo de
> laboratorio del framework **Crucible** (`demos/mds/downfall.c`) [11], que es un
> **simulador didáctico** (ver §4), **no** un exploit de silicio. No son código
> propio del grupo: los usamos y adaptamos para la demostración. Reproducen la
> **estructura** de un ataque GDS tal y como aparece en el artículo académico y en
> la documentación de Intel [2][6].

**Primitiva Flush+Reload (flush del canal).**

```c
#define FL_STRIDE_SHIFT 12                 // 4 KiB por valor: evita el prefetcher
unsigned char* fr = mmap(NULL, 256 << FL_STRIDE_SHIFT, PROT_READ|PROT_WRITE,
                         MAP_ANONYMOUS|MAP_PRIVATE, -1, 0);  // buffer de sondeo
unsigned long umbral = get_cache_hit_threshold();          // calibrado al arrancar

for (int i = 0; i < 256; i++)              // expulsa las 256 líneas de la caché
    tt_flush(&fr[i << FL_STRIDE_SHIFT]);
```

**Supresión de fallos.** En silicio real esto se consigue con **Intel TSX** o con
especulación tras una rama mal predicha; el PoC educativo usa un manejador de
`SIGSEGV` con `setjmp`/`longjmp` para no abortar cuando el acceso de `gather`
falla.

**Núcleo del ataque.** Una carga que falla alarga la ventana transitoria; dentro de
ella, `gather` entrega en el registro destino el **valor residual** del VRF en vez
del dato correcto. Ese valor se reduce a su byte bajo, se multiplica por el stride
y se usa para tocar `fr[byte]`, dejando la huella en caché. (El fragmento es
ensamblador en línea de GCC: los operandos `%0`–`%2` son de la sintaxis AT&T,
mientras que los registros `YMM` se escriben en orden Intel por legibilidad.)

**Reload.** El atacante recorre las 256 líneas midiendo tiempos; la única por
debajo del umbral delata el byte filtrado. El recorrido se hace en orden mezclado
para despistar al *prefetcher*. El bucle completo —`flush → (ventana + gather +
codificar) → reload`— se repite miles de veces y se **vota** el byte dominante.

```c
for (int i = 0; i < 256; i++) {
    int j = (i*167 + 13) & 255;                               // orden mezclado
    hits[j] = tt_access_time(&fr[j << 12]) < umbral;          // ¿acceso rápido?
}
for (int i = 0; i < 256; i++)
    if (hits[i]) printf("Recovered %x\n", i);                 // el byte filtrado
```

---

## 3. Mitigaciones

### 3.1 Microcódigo (principal) — INTEL-SA-00828

Intel publicó en **agosto de 2023** una actualización de **microcódigo** que
**bloquea el reenvío transitorio de los resultados de `gather`**, impidiendo que el
código atacante observe datos especulativos de esa instrucción [2][4]. Es la única
mitigación que ataca la raíz; internamente añade una **serialización** tras
`gather`.

- **Entrega**: por actualización de BIOS/UEFI del fabricante o por el sistema
  operativo al arrancar (`intel-microcode` en Linux; actualización acumulativa en
  Windows). En Red Hat, el paquete `microcode_ctl` ≥ 20230808 [10].
- **Control en Linux** [9]:
  - Parámetro de arranque `gather_data_sampling=` con valores `force` (usa el
    microcódigo si existe; si no, **deshabilita AVX**) u `off` (desactiva la
    mitigación; `mitigations=off` también la desactiva).
  - Estado en `/sys/devices/system/cpu/vulnerabilities/gather_data_sampling`, con
    valores como *Not affected*, *Vulnerable*, *Vulnerable: No microcode*,
    *Mitigation: Microcode* o *Mitigation: Microcode (locked)*.
  - El MSR `IA32_MCU_OPT_CTRL[GDS_MITG_LOCK]` permite **bloquear** la mitigación
    para que no pueda desactivarse en caliente.

### 3.2 Coste en rendimiento

- **Hasta ~50 %** de sobrecarga en cargas que usan `gather` en el camino crítico,
  según cifras que Intel comunicó a sus socios [2][7].
- Mediciones independientes de **Phoronix** sobre un **Core i7-1165G7** observaron
  caídas de entre **~11 % y ~39 %** en pruebas sintéticas y de HPC [7][8].
- En cargas que **no** usan `gather` intensivamente el impacto es pequeño o
  despreciable. Afecta sobre todo a **HPC, IA/ML y procesamiento numérico**
  vectorizado. Downfall **no** impacta a las instrucciones AVX en general, solo a
  las `vgather*` [10].

### 3.3 Otras medidas (parciales o desaconsejadas)

- **Deshabilitar la mitigación**: Intel y Moghimi lo consideran **mala idea**,
  porque incluso cargas sin `gather` mueven datos sensibles por los registros
  vectoriales (copias de memoria, cambios de contexto) [2].
- **Deshabilitar SMT (Hyper-Threading)**: reduce el escenario concurrente
  hilo-hermano, pero **no** elimina la fuga por alternancia en el mismo hilo.
- **Evitar `gather`/AVX** en software crítico: mitigación muy parcial, porque la
  víctima no necesita usar `gather` para filtrar.
- **Aislamiento de núcleos** (no compartir core entre inquilinos): defensa en
  profundidad en entornos de nube.

### 3.4 Detección

La detección es **difícil** [2]: el ataque se parece a una aplicación benigna
(bucles de acceso a memoria y medición de tiempos) y los antivirus comerciales no
lo detectan. En teoría, los contadores de rendimiento de hardware (PMC) podrían
delatar tasas anómalas de `clflush` o de fallos de caché, pero no es una defensa
fiable ni desplegada, y es evadible. La defensa efectiva es **preventiva**
(microcódigo), no por detección.

---

## 4. Resultados

Los resultados tienen dos partes: la **verificación del mecanismo** con el
simulador Crucible y las **medidas sobre máquinas reales** del grupo.

### 4.1 Verificación del mecanismo con Crucible

El framework **Crucible** [11] permite reproducir de forma didáctica el mecanismo
de Downfall en una máquina que **no** tiene por qué ser vulnerable, porque
**simula** la fuga por software y usa el canal de caché real de la CPU para la
recuperación.

> **Aviso de honestidad.** Crucible es un **simulador**, no un exploit de silicio.
> El valor no se "fuga" por ejecución transitoria real: el modelo software de
> buffers se **ceba** con la memoria de la víctima mediante instrumentación con
> **Intel PIN**. Además, el equipo de referencia (Intel Core Ultra 9 185H, **Meteor
> Lake**) **no pertenece** a las generaciones afectadas: un GDS de silicio real
> **no aplicaría**.

**Flujo con víctima real (PIN).**

1. La víctima (`lab/victim_vec.c`) ejecuta en bucle una carga vectorial de 32 bytes
   sobre el secreto.
2. El *pintool* instrumenta ese acceso y lo notifica por `127.0.0.1:2851`.
3. El hilo *listener* del atacante copia la línea de caché al buffer simulado →
   `gds_buffer` = secreto.
4. El atacante ejecuta `gather` sobre una dirección que falla; Crucible intercepta
   el fallo y devuelve `gds_buffer`.
5. El atacante codifica el byte en caché (Flush+Reload) y lo recupera.

**Evidencia obtenida.**

| Secreto de la víctima | Byte dominante | Proporción |
| --- | --- | --- |
| `0xca` | `ca` | 38031 / 38276 (**99,4 %**) |
| `0x3d` | `3d` | 34173 / 34343 (**99,5 %**) |

Al cambiar el secreto cambia el byte recuperado: se lee la **memoria real de la
víctima**, no una constante del YAML. El ruido restante (<1 %) proviene del
*prefetcher* en el Flush+Reload; el README de Crucible recomienda **desactivar los
prefetchers** antes de los experimentos para reducirlo [11].

**Control negativo.** Repetir el ataque con `0x3d` es otro caso positivo, no un
control. Para descartar que el byte salga "por casualidad" se ejecutó el mismo
montaje en dos situaciones en las que el ataque **no** debería funcionar, con el
secreto `0xca` en la memoria de la víctima y 45 s de captura en cada una:

- **Víctima parada:** la víctima escribe el secreto y se queda en un bucle `pause`
  sin volver a leerlo, así que nunca ejecuta la carga vectorial que llena el
  `gds_buffer`.
- **Mitigación simulada:** la víctima normal, pero con `emulate_gds: 0` en la
  configuración, de modo que Crucible no reenvía ningún dato al `gather` del
  atacante.

| Situación | Byte dominante | Lecturas con `ca` |
| --- | --- | --- |
| Caso positivo (referencia, 45 s) | `ca` (98,7 %) | 34452 / 34895 |
| Víctima parada | `00` (98,1 %) | **0** / 35211 |
| Mitigación simulada | ninguno (máx. 5 / 105) | **0** / 105 |

En los dos casos el secreto desaparece por completo. Con la víctima parada, el
canal sigue funcionando al mismo ritmo que en el caso positivo (unas 35 000
lecturas), pero lo que recupera es `00`, el contenido vacío del buffer, porque nada
lo ha llenado. Con la mitigación no llega ningún dato al atacante y solo queda
ruido de fondo. Junto con el cambio de `0xca` a `0x3d`, esto muestra que el byte
recuperado depende de que la víctima acceda al secreto y de que exista el reenvío
GDS (aquí simulado), y no del canal Flush+Reload por sí solo.

**Cómo lanzarlo.**

```bash
# Arranque sintético (sin PIN, sin root)
./lab.sh build
./lab.sh run downfall      # debe recuperar 0xca
./lab.sh check

# Con víctima real instrumentada por PIN
./lab/demo-downfall-victim.sh 0xca 60     # domina 'ca'
./lab/demo-downfall-victim.sh 0x3d 45     # domina '3d'

# Control negativo: no debe aparecer 'ca'
./lab/control-negativo-downfall.sh victima-parada 45
./lab/control-negativo-downfall.sh mitigacion 45
```

### 4.2 Medidas sobre máquinas reales del grupo

*(Tabla a rellenar con los equipos del grupo; usad `anexos/check_gds.sh`.)*

| Equipo | CPU · generación | AVX2 / AVX-512 | Estado GDS | Microcódigo |
| --- | --- | --- | --- | --- |
| equipo 1 | — | — | — | — |
| equipo 2 | — | — | — | — |
| equipo 3 | — | — | — | — |
| equipo 4 | — | — | — | — |
| equipo 5 | — | — | — | — |

El estado se obtiene de
`/sys/devices/system/cpu/vulnerabilities/gather_data_sampling`. Si alguno de los
equipos es un **Intel Core de 6.ª a 11.ª generación**, es una máquina **afectada de
verdad** y conviene destacarlo.

### 4.3 Coste del parche en una máquina afectada

*(A medir si el grupo dispone de un equipo afectado; usad
`anexos/bench_gather.sh`.)* Se ejecuta un microbenchmark intensivo en `gather` dos
veces —con la mitigación activa y arrancando con `gather_data_sampling=off`— y se
compara. El número propio se contrasta con el ~50 % de Intel y el ~39 % de Phoronix
[7][8].

| Configuración | Tiempo / throughput | Sobrecarga |
| --- | --- | --- |
| Mitigación activa | — | — |
| `gather_data_sampling=off` | — | (referencia) |

> Si ningún equipo del grupo es vulnerable, indicadlo explícitamente y presentad
> el resultado como lo que es: una verificación del **mecanismo** (Crucible) más el
> **inventario de estado** de las máquinas reales, sin medida de coste propia.

---

## 5. Conclusiones

**Puntos fuertes de la vulnerabilidad (desde la óptica del atacante).**

- No requiere privilegios ni cooperación de la víctima, que **ni siquiera usa
  `gather`** [2][9].
- Cruza casi todas las fronteras de aislamiento: proceso, VM, usuario/kernel y
  **SGX** [2].
- Es rápida: permite robar una clave AES en segundos y se construyó en ~2 semanas
  [2].
- Afecta a una enorme base instalada: ~9 años de CPUs y la mayoría del mercado de
  servidores [2].

**Puntos débiles / limitaciones.**

- Necesita **código local** del atacante en el **mismo núcleo físico**; no hay
  ataque puramente remoto, y el navegador es solo teórico [2].
- Es **muestreo estadístico**: el atacante no elige el dato y debe repetir y votar
  [9].
- Tiene **mitigación de raíz** por microcódigo, activada por defecto una vez
  instalada [10].
- Las microarquitecturas nuevas (Alder Lake y posteriores) **no** están afectadas
  [5].

**Lecciones de diseño.**

- El **aislamiento impuesto por software** (SO, hipervisor, enclaves) puede quedar
  **anulado** por el comportamiento interno del hardware [2].
- La causa no es un error puntual sino una **optimización de rendimiento** que
  llevaba años desplegada; las estructuras **compartidas** (VRF, LFB, *fill
  buffers*) necesitan cuidado extra, y el propio autor advierte que otros
  fabricantes con SRAM compartida deberían revisarlo [2].
- Las defensas de MDS (`VERW` al cambiar de contexto) **no** cubrían el VRF
  expuesto por `gather`, por eso hizo falta microcódigo específico [2].
- La mitigación crea una **tensión real** en HPC/IA por su coste, lo que tienta a
  desactivarla —algo **desaconsejado** [2][7].

---

## 6. Anexos

### 6.1 Comparación con la familia de ataques transitorios

| Ataque | Año | Fuente de la fuga | Frontera principal | Raíz |
| --- | --- | --- | --- | --- |
| **Spectre** | 2018 | Predicción de saltos (BPU) | Dentro del proceso / sandbox | Predicción de bifurcaciones |
| **Meltdown** | 2018 | Caché de datos L1 (carga con fallo) | Usuario → kernel | Reordenamiento tras excepción |
| **RIDL / ZombieLoad / Fallout (MDS)** | 2019 | LFB, *store buffer*, *load ports* | Entre dominios (SMT) | Muestreo de buffers internos |
| **Downfall (GDS/GVI)** | 2023 | VRF / buffers SIMD vía `gather` | Entre dominios + SGX | Reenvío especulativo de `gather` |

### 6.2 Línea temporal de la divulgación

| Fecha | Hito |
| --- | --- |
| 2014–2015 | Primeros procesadores afectados llegan al mercado (Skylake) [2] |
| 24 ago 2022 | Moghimi notifica la vulnerabilidad a Intel [2] |
| ago 2022 – ago 2023 | Embargo coordinado de casi un año [2] |
| 8 ago 2023 | Intel publica INTEL-SA-00828 y el microcódigo [4] |
| 9 ago 2023 | Presentación en Black Hat USA 2023 [2] |
| 11 ago 2023 | Presentación en USENIX Security Symposium 2023 [3] |

### 6.3 Glosario

- **AVX2 / AVX-512**: extensiones vectoriales de x86-64.
- **`gather` / `VPGATHER`**: instrucción que reúne elementos dispersos de memoria
  en un registro vectorial.
- **VRF (Vector Register File)**: banco de registros vectoriales interno.
- **Ventana transitoria**: intervalo de ejecución especulativa antes de descartar.
- **Flush+Reload**: canal lateral de caché basado en tiempos de acceso.
- **SMT / Hyper-Threading**: dos hilos lógicos compartiendo un núcleo físico.
- **MDS**: Microarchitectural Data Sampling (familia RIDL/ZombieLoad/Fallout).
- **SGX**: enclaves seguros de Intel.
- **Microcódigo**: firmware de bajo nivel de la CPU, actualizable.
- **GDS / GVI**: Gather Data Sampling / Gather Value Injection.

### 6.4 Bibliografía (IEEE)

Todas las URL fueron consultadas el 30 de noviembre de 2026.

- [1] MITRE / NIST NVD, «CVE-2022-40982». [En línea]. Disponible en:
  https://nvd.nist.gov/vuln/detail/CVE-2022-40982
- [2] D. Moghimi, «Downfall», *downfall.page*, 2023. [En línea]. Disponible en:
  https://downfall.page/
- [3] D. Moghimi, «Downfall: Exploiting Speculative Data Gathering», en *Proc. 32nd
  USENIX Security Symposium*, Anaheim, CA, EE. UU., ago. 2023, pp. 7179–7193,
  ISBN 978-1-939133-37-3. [En línea]. Disponible en:
  https://www.usenix.org/conference/usenixsecurity23/presentation/moghimi
- [4] Intel, «Gather Data Sampling / CVE-2022-40982 / INTEL-SA-00828», *Intel
  Security Advisory*, 8 ago. 2023. [En línea]. Disponible en:
  https://www.intel.com/content/www/us/en/security-center/advisory/intel-sa-00828.html
- [5] Intel, «Affected Processors: Transient Execution Attacks & Related Security
  Issues». [En línea]. Disponible en:
  https://www.intel.com/content/www/us/en/developer/topic-technology/software-security-guidance/processors-affected-consolidated-product-cpu-model.html
- [6] Intel, «Gather Data Sampling», *Software Security Guidance*. [En línea].
  Disponible en:
  https://www.intel.com/content/www/us/en/developer/articles/technical/software-security-guidance/technical-documentation/gather-data-sampling.html
- [7] M. Larabel, «Initial Benchmarks Of The Intel Downfall Mitigation Performance
  Impact», *Phoronix*, 9 ago. 2023. [En línea]. Disponible en:
  https://www.phoronix.com/review/intel-downfall-benchmarks
- [8] Z. Liu, «Intel's Downfall Mitigations Drop Performance Up to 39%, Tests
  Show», *Tom's Hardware*, ago. 2023. [En línea]. Disponible en:
  https://www.tomshardware.com/news/intel-downfall-mitigation-performance-drop-linux
- [9] «GDS — Gather Data Sampling», *The Linux Kernel documentation*. [En línea].
  Disponible en:
  https://docs.kernel.org/admin-guide/hw-vuln/gather_data_sampling.html
- [10] Red Hat, «Gather Data Sampling vulnerability (GDS) — CVE-2022-40982». [En
  línea]. Disponible en: https://access.redhat.com/solutions/7027704
- [11] T. Hornetz, L. Gerlach y M. Schwarz, «Crucible: Retrofitting Commodity CPUs
  with Vulnerabilities via Transparent Software Emulation», en *Proc. IEEE Symp.
  Security and Privacy (S&P)*, 2026. [En línea]. Disponible en:
  https://cispa.de/en/research/publications/104816-crucible-retrofitting-commodity-cpus-with-vulnerabilities-via-transparent-software-emulation
