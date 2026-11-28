# Downfall (CVE-2022-40982) — Documentación técnica completa

> **Qué es este documento.** Complementa y completa el informe `Hardware.pdf`, que
> termina en la sección *2.4 Modelo de amenaza*. Aquí se recupera íntegro ese
> contenido (de forma resumida, para que el documento se sostenga por sí mismo) y
> se añade todo lo que faltaba y que los propios objetivos del PDF prometían:
> **la técnica hermana GVI, las mitigaciones y su coste en rendimiento, la
> verificación experimental con Crucible, la detección, la línea temporal de
> divulgación, la comparación con la familia de ataques transitorios y las
> conclusiones**. Las fuentes están citadas con la notación `[n]` y recogidas,
> además, en el documento separado [`FUENTES.md`](FUENTES.md).

| Campo | Valor |
| --- | --- |
| **Nombre** | Downfall |
| **Técnicas** | Gather Data Sampling (GDS) y Gather Value Injection (GVI) |
| **Identificador** | CVE-2022-40982 [1] |
| **Aviso del fabricante** | INTEL-SA-00828 [5] |
| **Severidad** | CVSS 6.5 (Medium) [1] |
| **Descubridor** | Daniel Moghimi (Google) [2][4] |
| **Publicación** | USENIX Security Symposium 2023; Black Hat USA 2023 [2][4] |
| **Notificación a Intel** | 24 de agosto de 2022 [2] |
| **Divulgación pública** | 8–11 de agosto de 2023 (embargo de casi un año) [2] |
| **Afectados** | Intel Core 6.ª (Skylake) a 11.ª gen (Tiger Lake / Rocket Lake) y Xeon derivados [2][3][5] |
| **No afectados** | Alder Lake y posteriores; AMD; ARM [3][5] |
| **Familia** | Ejecución transitoria / muestreo microarquitectónico (MDS) |

---

## Índice

1. [Resumen ejecutivo](#1-resumen-ejecutivo)
2. [Contexto: ejecución especulativa y canales laterales](#2-contexto-ejecución-especulativa-y-canales-laterales)
3. [La instrucción `gather` y el origen del fallo](#3-la-instrucción-gather-y-el-origen-del-fallo)
4. [Cómo actúa: Gather Data Sampling (GDS) paso a paso](#4-cómo-actúa-gather-data-sampling-gds-paso-a-paso)
5. [Gather Value Injection (GVI)](#5-gather-value-injection-gvi)
6. [Procesadores afectados y no afectados](#6-procesadores-afectados-y-no-afectados)
7. [Modelo de amenaza y escenarios demostrados](#7-modelo-de-amenaza-y-escenarios-demostrados)
8. [Anatomía del exploit (código comentado)](#8-anatomía-del-exploit-código-comentado)
9. [Mitigaciones y coste en rendimiento](#9-mitigaciones-y-coste-en-rendimiento)
10. [Detección](#10-detección)
11. [Verificación experimental con Crucible](#11-verificación-experimental-con-crucible)
12. [Comparación con la familia de ataques transitorios](#12-comparación-con-la-familia-de-ataques-transitorios)
13. [Línea temporal de la divulgación](#13-línea-temporal-de-la-divulgación)
14. [Conclusiones](#14-conclusiones)
15. [Glosario](#15-glosario)
16. [Fuentes](#16-fuentes)

---

## 1. Resumen ejecutivo

**Downfall** es una vulnerabilidad de ejecución transitoria presentada por Daniel
Moghimi en el 32.º USENIX Security Symposium (2023) [2][4]. Afecta a los
procesadores Intel Core de la 6.ª a la 11.ª generación (y a los Xeon derivados de
esas microarquitecturas), es decir, a prácticamente todo el parque Intel vendido
entre 2015 y 2021 [2][3]. El fallo reside en la instrucción vectorial `gather`
(AVX2/AVX-512): durante la ejecución especulativa, `gather` **reenvía datos
residuales del fichero de registros vectoriales (VRF) y de los buffers SIMD
internos** a instrucciones dependientes, en lugar de los datos que realmente
debería cargar [2][5]. Un atacante local, sin privilegios, que comparta el mismo
núcleo físico que la víctima, puede capturar esos datos residuales mediante un
canal lateral de caché (Flush+Reload) y reconstruir secretos ajenos: contraseñas,
claves de cifrado, datos del kernel u otros procesos [2].

El propio autor demostró la extracción de **claves AES de 128 y 256 bits de
OpenSSL en segundos**, el espionaje de caracteres y la fuga de datos a través de
fronteras de aislamiento que se consideraban sólidas: entre procesos, entre
usuario y kernel, entre máquinas virtuales e incluso desde enclaves Intel SGX [2].
El ataque tardó **dos semanas en construirse** de principio a fin y solo requiere
compartir el núcleo físico, algo habitual con multitarea apropiativa y SMT [2].

Intel publicó una actualización de **microcódigo** (INTEL-SA-00828) en agosto de
2023 que bloquea el reenvío transitorio de `gather`; la contrapartida es una
pérdida de rendimiento de **hasta el 50 %** en cargas intensivas en esa
instrucción, según Intel [2][5], con mediciones independientes de hasta el 39 %
en ciertas pruebas [6].

> **Severidad CVSS 6.5 (Medium).** La puntuación es moderada porque exige ejecución
> local y porque el atacante *muestrea* (no elige qué dato lee); sin embargo, el
> impacto real es alto por la ubicuidad del hardware y por la posibilidad de
> extraer claves criptográficas completas [1][2].

---

## 2. Contexto: ejecución especulativa y canales laterales

### 2.1 Ejecución fuera de orden y especulativa

Los procesadores Intel modernos optimizan el rendimiento combinando **ejecución
fuera de orden** y **ejecución especulativa**. Cuando la CPU encuentra una
instrucción de alta latencia (por ejemplo, un acceso a memoria que falla en
caché), en lugar de detener el *pipeline* anticipa un camino de ejecución probable
y continúa procesando instrucciones posteriores:

- **Si la predicción acierta**, se gana rendimiento.
- **Si la predicción falla**, los resultados calculados especulativamente se
  descartan a nivel **arquitectónico** (no son visibles para el programa), pero
  los **efectos secundarios en estructuras microarquitectónicas compartidas**
  (cachés, buffers, predictores) **persisten**.

Esa divergencia entre el **estado arquitectónico** (lo que el programa ve) y el
**estado microarquitectónico** (lo que de verdad ocurre dentro del silicio) es el
fundamento de Spectre, Meltdown y de los ataques de muestreo de datos
microarquitectónicos (MDS): RIDL, Fallout, ZombieLoad y, ahora, Downfall [2].

### 2.2 Ventana transitoria

El breve intervalo entre que se ejecutan instrucciones especulativas y que la CPU
descubre que debe descartarlas se llama **ventana transitoria**. Durante ella, un
atacante puede hacer que una instrucción dependiente deje una "huella" en la caché
en función de un dato secreto. Aunque el resultado se descarte, la huella
permanece y puede leerse después midiendo tiempos de acceso.

### 2.3 Canal lateral de caché: Flush+Reload

**Flush+Reload** es la técnica estándar para convertir un estado
microarquitectónico en información legible:

1. **Flush.** El atacante expulsa de la caché (con `clflush`) las 256 líneas de un
   buffer de sondeo, una por cada posible valor de un byte.
2. **Transmisión.** El código transitorio usa el byte secreto como índice y accede
   a `buffer[secreto × stride]`, cargando esa línea en caché.
3. **Reload.** El atacante recorre las 256 líneas y mide el tiempo de acceso a cada
   una. La única que responde **por debajo del umbral de acierto de caché** (cache
   hit) es la del valor secreto. Así se infiere el byte sin leerlo directamente.

El *stride* (típicamente 4 KiB, una página) separa las líneas para que el
*prefetcher* no contamine la medida. El **umbral de tiempo** que distingue un
acierto de un fallo de caché se calibra al arrancar.

---

## 3. La instrucción `gather` y el origen del fallo

Desde la microarquitectura Haswell, x86-64 incluye la instrucción **`VPGATHER`**
(AVX2 y AVX-512), diseñada para acelerar la carga de **elementos dispersos** de
memoria en un único registro vectorial a partir de un vector de índices. En lugar
de varias cargas sueltas, una sola instrucción reúne, por ejemplo, 8 enteros de 8
direcciones distintas.

Su implementación en hardware es **compleja**: el procesador descompone `gather`
internamente en múltiples **micro-operaciones** que interactúan con la memoria y
con el **fichero de registros vectoriales (VRF)** a través de **buffers
intermedios** temporales. Es precisamente en esa gestión interna donde nace
Downfall: bajo ciertas optimizaciones, el reenvío especulativo (*store-to-load
forwarding* y mecanismos análogos dentro de la unidad `gather`) entrega **valores
residuales de usos anteriores** de esos registros/buffers —posiblemente
pertenecientes a **otro hilo hermano (SMT)** o a un contexto anterior— en lugar de
los datos legítimos [2][5].

> **Idea clave.** El atacante no necesita que la víctima ejecute `gather`. Basta
> con que los datos de la víctima **pasen por los buffers SIMD**, lo que ocurre con
> operaciones muy comunes: lecturas vectoriales, cifrado **AES-NI** o copias de
> memoria con `REP MOV` (la base de `memcpy`) [2].

---

## 4. Cómo actúa: Gather Data Sampling (GDS) paso a paso

**Gather Data Sampling (GDS)** es la técnica que corresponde al CVE-2022-40982.
Explota el comportamiento anterior para muestrear datos residuales y filtrarlos por
un canal de caché. La secuencia es:

1. **Preparación de la ventana transitoria.** El atacante provoca condiciones que
   retrasan la resolución de instrucciones previas (por ejemplo, un fallo de
   caché deliberado o una dirección que falla), alargando la ventana especulativa.
2. **Ejecución de `gather`.** Bajo esas condiciones, `gather` reenvía
   transitoriamente **un valor residual** del VRF/buffers SIMD en vez del dato
   correcto.
3. **Codificación del valor.** Una instrucción dependiente usa ese valor residual
   como **índice** sobre un buffer de sondeo controlado por el atacante, dejando una
   huella en una línea de caché concreta.
4. **Recuperación por tiempos (Flush+Reload).** El atacante identifica qué línea
   responde rápido e infiere el byte filtrado.

Descartar los resultados de la ejecución transitoria **no borra** el efecto sobre
la caché: el dato se recupera indirectamente aunque nunca llegue a ser un
resultado arquitectónico legítimo.

**Naturaleza de muestreo.** GDS no permite "leer la dirección X y obtener su
contenido". El atacante obtiene **muestras** de datos residuales cuya utilidad
depende de la actividad de la víctima y de las condiciones de ejecución; debe
**repetir** el ataque muchas veces y **filtrar** estadísticamente los resultados
hasta reconstruir algo útil (p. ej., agrupando por frecuencia el byte dominante en
cada posición de una clave).

```
   VÍCTIMA (hilo hermano)                     ATACANTE (mismo núcleo físico)
 ┌───────────────────────┐                 ┌───────────────────────────────┐
 │  AES-NI / memcpy /     │   datos pasan   │ 1. flush del buffer de sondeo │
 │  carga vectorial       │──por buffers───▶│ 2. abre ventana transitoria   │
 │                        │     SIMD        │ 3. VPGATHER -> valor RESIDUAL │
 └───────────────────────┘      │          │ 4. codifica byte en caché     │
                                 ▼          │ 5. Flush+Reload -> byte        │
                    [ VRF / buffers SIMD compartidos ]   repetir x N muestras │
                                            └───────────────────────────────┘
```

---

## 5. Gather Value Injection (GVI)

Además de GDS, Moghimi describe una segunda técnica: **Gather Value Injection
(GVI)** [2]. Combina la fuga de `gather` con la idea de **inyección** del ataque
**LVI (Load Value Injection)**: en lugar de limitarse a *muestrear* datos
residuales, el atacante **induce** a que la víctima consuma transitoriamente un
valor controlado/residual proporcionado por la unidad `gather`, alterando el flujo
especulativo de la víctima para forzar fugas más dirigidas.

En la práctica, GDS es la técnica central del CVE y la que se demuestra para robar
claves; GVI amplía el modelo mostrando que la misma raíz (el reenvío defectuoso de
`gather`) sirve tanto para *extraer* como para *inyectar*. La mitigación de
microcódigo que corta el reenvío transitorio de `gather` neutraliza ambas [2][5].

---

## 6. Procesadores afectados y no afectados

**Afectados.** Procesadores Intel que implementan `gather` (AVX2/AVX-512) con el
reenvío especulativo defectuoso desde el VRF. El rango cubre ~9 años de
producción [2][3][5]:

- **Intel Core 6.ª gen (Skylake, 2015)** hasta **11.ª gen (Tiger Lake y Rocket
  Lake, 2021)**.
- Familias **Xeon** derivadas: **Skylake-SP, Cascade Lake, Ice Lake-SP**, muy
  desplegadas en servidores y nube pública.

**No afectados** [3][5]:

- Microarquitecturas **posteriores**: **Alder Lake (12.ª), Raptor Lake, Sapphire
  Rapids** — rediseñaron el hardware responsable del fallo.
- **AMD**: implementa `VPGATHER` como secuencia microcodificada que serializa los
  accesos y no reutiliza el VRF como lo hacía Intel.
- **ARM**: no tiene una instrucción análoga con el mismo patrón microarquitectónico
  (ni en NEON ni en SVE).
- Procesadores **Atom/Celeron** que no implementan AVX2.

> **Alcance real.** Intel supera el **70 % del mercado de servidores** [2]. En la
> práctica, los grandes proveedores de nube pública (AWS, Microsoft Azure, Google
> Cloud) operaron durante casi una década con flotas Skylake-SP / Cascade Lake /
> Ice Lake-SP vulnerables, hasta el parche coordinado de agosto de 2023.

El listado completo y actualizado está en el aviso **INTEL-SA-00828** [5] y en la
tabla consolidada de productos afectados de Intel [7].

---

## 7. Modelo de amenaza y escenarios demostrados

**Supuestos del atacante** [2]:

- Atacante **local**, **sin privilegios**, que ejecuta **código nativo** en el
  **mismo núcleo físico** que la víctima.
- Dos variantes: concurrencia en **hilos hermanos (SMT)** del mismo núcleo, o
  **alternancia** en el mismo hilo por cambios de contexto.
- No necesita ninguna vulnerabilidad de software en la víctima; **tampoco elige el
  dato** (es muestreo). La víctima **no** necesita usar `gather`.

**Escenarios demostrados por el autor** [2]:

| Frontera cruzada | Demostración |
| --- | --- |
| **Entre procesos** | Espionaje de caracteres imprimibles de otro proceso |
| **Entre usuarios** | Robo de **claves AES de 128/256 bits** de OpenSSL en segundos |
| **Entre máquinas virtuales** | Extracción de claves entre VMs del mismo host |
| **Usuario → kernel** | Fuga de datos del kernel de Linux (con módulo de prueba) |
| **Enclaves Intel SGX** | Fuga desde el enclave (el SO hostil es el modelo propio de SGX) |

**Fuera de alcance:** ataques puramente **remotos** (siempre hace falta código del
atacante en la máquina, aunque pueda dispararse desde la red código vulnerable de
la víctima) y, en la práctica, la explotación desde **navegadores web**, que por
ahora es solo teórica [2].

---

## 8. Anatomía del exploit (código comentado)

> **Contexto.** Los fragmentos siguientes proceden del **demo de laboratorio de
> este repositorio** (`demos/mds/downfall.c`), que es un **simulador didáctico**
> (ver §11), no un exploit de silicio. Reproducen fielmente la **estructura** de un
> ataque GDS tal y como aparece en el artículo académico y en la documentación
> técnica de Intel [2][8]. Se incluyen para la exposición.

### 8.1 Primitiva Flush+Reload

```c
#define FL_STRIDE_SHIFT 12                 // 4 KiB por valor: evita el prefetcher
unsigned char* fr = mmap(NULL, 256 << FL_STRIDE_SHIFT, PROT_READ|PROT_WRITE,
                         MAP_ANONYMOUS|MAP_PRIVATE, -1, 0);  // buffer de sondeo
unsigned long umbral = get_cache_hit_threshold();          // calibrado al arrancar

// FLUSH: expulsa las 256 líneas de la caché
for (int i = 0; i < 256; i++)
    tt_flush(&fr[i << FL_STRIDE_SHIFT]);
```

### 8.2 Supresión de fallos (para sobrevivir al acceso que falla)

```c
jmp_buf fault_ret;
void handler(int sig) { longjmp(fault_ret, 1); }   // atrapa el SIGSEGV
signal(SIGSEGV, handler);

if (!setjmp(fault_ret)) {
    /* ... ventana transitoria + gather ... */     // si falla, salta aquí
}
```

> En silicio real esto suele hacerse con **Intel TSX** (transacciones) o con
> supresión por *branch misprediction*; los PoC educativos usan un manejador de
> `SIGSEGV` + `setjmp`/`longjmp` para no abortar.

### 8.3 Núcleo del ataque: `gather` transitorio + codificación

```asm
vpcmpeqb %ymm0, %ymm0, %ymm0      ; máscara = todo 1s (gather activo en todos los lanes)
vpxor    %ymm1, %ymm1, %ymm1      ; vector de índices = 0

mov (%0), %0                      ; carga que FALLA -> alarga la ventana transitoria

vpgatherdd %ymm0, 0(%1,%ymm1,1), %ymm2  ; DOWNFALL: ymm2 recibe el valor RESIDUAL

; --- codificar el byte bajo de ymm2 en la caché ---
movq %xmm2, %0                    ; copiar el valor filtrado a un registro
and  $0xff, %0                    ; quedarse con el byte menos significativo
shl  $12, %0                      ; multiplicar por el stride (4 KiB)
mov  (%2,%0,1), %0                ; tocar fr[byte*stride] -> deja huella en caché
ud2                               ; instrucción ilegal -> fin de la ventana
```

### 8.4 Reload: recuperar el byte por tiempos

```c
for (int i = 0; i < 256; i++) {
    int j = (i*167 + 13) & 255;                        // orden mezclado: anti-prefetch
    hits[j] = tt_access_time(&fr[j << FL_STRIDE_SHIFT]) < umbral;  // ¿fue rápido?
}
for (int i = 0; i < 256; i++)
    if (hits[i]) printf("Recovered %x\n", i);          // el byte filtrado
```

**Bucle completo del atacante:** `flush → (ventana transitoria + gather + encode)
→ reload`, repetido `N` veces. Como es muestreo, se acumulan miles de rondas y se
toma el **byte dominante** por histograma (ver el simulador en `web/`).

---

## 9. Mitigaciones y coste en rendimiento

### 9.1 Microcódigo (principal) — INTEL-SA-00828

Intel publicó en **agosto de 2023** una actualización de **microcódigo** que
**bloquea el reenvío transitorio de los resultados de `gather`**, impidiendo que el
código atacante observe datos especulativos de esa instrucción [2][5]. Es la
mitigación recomendada y la única que ataca la raíz del problema. Internamente
añade una barrera (serialización) tras `gather`.

- **Entrega**: por actualización de BIOS/UEFI del fabricante o por el sistema
  operativo al arrancar (`intel-microcode` en Linux; actualización acumulativa en
  Windows).
- **Control en el kernel de Linux**: parámetro de arranque
  `gather_data_sampling=` (`force`/`off`) y estado visible en
  `/sys/devices/system/cpu/vulnerabilities/gather_data_sampling`.

### 9.2 Coste en rendimiento

- **Hasta ~50 %** de sobrecarga en cargas que usan `gather` en el camino crítico,
  según Intel [2][5].
- Mediciones independientes (Phoronix / Tom's Hardware) observaron caídas de
  **hasta ~39 %** en ciertas pruebas sintéticas y de HPC [6].
- En cargas que **no** usan `gather` intensivamente, el impacto es pequeño o
  despreciable. El problema afecta sobre todo a **HPC, IA/ML y procesamiento
  numérico** vectorizado.

### 9.3 Otras medidas (parciales o desaconsejadas)

- **Deshabilitar la mitigación**: Intel y Moghimi lo consideran **mala idea**,
  porque incluso cargas sin `gather` mueven datos sensibles por los registros
  vectoriales (copias de memoria, cambios de contexto) [2].
- **Deshabilitar SMT (Hyper-Threading)**: reduce el escenario concurrente
  hilo-hermano, pero **no** elimina la fuga por alternancia en el mismo hilo; no es
  sustituto del microcódigo.
- **Evitar `gather`/AVX** en software crítico: mitigación muy parcial; la víctima
  no necesita usar `gather` para filtrar.
- **Aislamiento de núcleos** (no compartir core entre inquilinos): medida de
  defensa en profundidad en entornos de nube.

---

## 10. Detección

La detección es **difícil** [2]:

- El ataque **se parece a una aplicación benigna** (bucles de acceso a memoria y
  medición de tiempos); los **antivirus comerciales no lo detectan**.
- En teoría, los **contadores de rendimiento de hardware (HPC/PMC)** podrían
  delatarlo (tasas anómalas de `clflush`, fallos de caché o uso de `gather`), pero
  no es una defensa desplegada de forma fiable y es evadible.
- La defensa efectiva es **preventiva** (microcódigo), no por detección.

---

## 11. Verificación experimental con Crucible

Este repositorio (**Crucible**) permite **reproducir de forma didáctica** el
mecanismo de Downfall en una máquina que **no** tiene por qué ser vulnerable,
porque Crucible **simula** la fuga por software y usa el canal de caché real de la
CPU para la recuperación. Es la pieza que cubre el objetivo de *"verificación
experimental"* del informe.

> **Aviso de honestidad (importante para la exposición).** Crucible es un
> **simulador**, no un exploit de silicio. El valor no se "fuga" por ejecución
> transitoria real: la función `leak_gather()` (`src/leakage_source.c`) devuelve el
> `gds_buffer` de un **modelo software de buffers**, que se **ceba** con la memoria
> de la víctima mediante instrumentación con **Intel PIN**. Además, el equipo de
> referencia (Intel Core Ultra 9 185H, **Meteor Lake**) **no pertenece** a las
> generaciones afectadas: un GDS de silicio real **no aplicaría**. Ver
> [`lab/DOWNFALL-VICTIM.md`](../lab/DOWNFALL-VICTIM.md).

### 11.1 Flujo del dato en la demo con víctima real (PIN)

1. La víctima (`lab/victim_vec.c`) ejecuta en bucle `vmovdqa (secreto), ymm0` —una
   carga vectorial de 32 bytes.
2. El *pintool* (`src/tools/victim-tracer.cpp`) instrumenta ese acceso y lo envía
   por `127.0.0.1:2851`.
3. El hilo *listener* del atacante recibe la notificación y, al ser carga
   vectorial, hace `memcpy(gds_buffer, cache_line, 0x40)` → **`gds_buffer` = secreto**.
4. El atacante (`demos/mds/downfall.c`) ejecuta `vpgatherdd` sobre una dirección que
   falla; Crucible intercepta el fallo y `leak_gather()` → `probe_gds()` devuelve
   `gds_buffer` (el secreto).
5. El atacante codifica el byte en caché (Flush+Reload) y lo recupera:
   `Recovered ca`.

### 11.2 Evidencia obtenida

| Secreto de la víctima | Byte dominante recuperado | Proporción |
| --- | --- | --- |
| `0xca` | `ca` | 38031 / 38276 (**99,4 %**) |
| `0x3d` (control negativo) | `3d` | 34173 / 34343 (**99,5 %**) |

Al cambiar el secreto de la víctima cambia el byte recuperado: se lee la **memoria
real de la víctima**, no una constante del YAML. El ruido restante (<1 %) proviene
del *prefetcher* en el Flush+Reload, normal en este canal.

### 11.3 Cómo lanzarlo

```bash
# Arranque sintético (sin PIN, sin root)
./lab.sh build
./lab.sh run downfall      # debe recuperar 0xca
./lab.sh check

# Con víctima real instrumentada por PIN (verificado)
./lab/demo-downfall-victim.sh 0xca 60     # caso positivo: domina 'ca'
./lab/demo-downfall-victim.sh 0x3d 45     # control negativo: domina '3d'
```

Ver [`LABORATORIO.md`](../LABORATORIO.md) y [`lab/DOWNFALL-VICTIM.md`](../lab/DOWNFALL-VICTIM.md).

---

## 12. Comparación con la familia de ataques transitorios

| Ataque | Año | Fuente de la fuga | Frontera principal | Raíz |
| --- | --- | --- | --- | --- |
| **Spectre** | 2018 | Especulación de saltos (BPU) | Dentro del proceso / sandbox | Predicción de bifurcaciones |
| **Meltdown** | 2018 | Caché de datos L1 (carga con fallo) | Usuario → kernel | Reordenamiento tras excepción |
| **RIDL / ZombieLoad / Fallout (MDS)** | 2019 | LFB, *store buffer*, *load ports* | Entre dominios (SMT) | Muestreo de buffers internos |
| **Downfall (GDS/GVI)** | 2023 | **VRF / buffers SIMD vía `gather`** | Entre dominios (SMT / contexto) | Reenvío especulativo de `gather` |

Downfall es, conceptualmente, un **MDS de nueva generación** centrado en los
**registros vectoriales**. El propio autor lo presenta como sucesor de **Meltdown**
y **Fallout** (de ahí el nombre), señalando que *"en esta trilogía, Downfall
derrota de nuevo todas las mitigaciones anteriores"* [2]. Las defensas de MDS
(limpiar buffers con `VERW` al cambiar de contexto) **no** cubren el VRF expuesto
por `gather`, por eso hizo falta microcódigo específico.

---

## 13. Línea temporal de la divulgación

| Fecha | Hito |
| --- | --- |
| 2014–2015 | Primeros procesadores afectados llegan al mercado (Skylake) [2] |
| **24 ago 2022** | Moghimi notifica la vulnerabilidad a Intel [2] |
| ago 2022 – ago 2023 | Embargo coordinado de **casi un año** [2] |
| **8 ago 2023** | Intel publica el aviso **INTEL-SA-00828** y el microcódigo [5] |
| **9 ago 2023** | Presentación en **Black Hat USA 2023** [2] |
| **11 ago 2023** | Presentación en **USENIX Security Symposium 2023** [4] |

---

## 14. Conclusiones

- Downfall confirma, una vez más, que **el aislamiento impuesto por software**
  (SO, hipervisor, enclaves) puede quedar **anulado** por el comportamiento interno
  del hardware. Las fronteras entre procesos, VMs, usuario/kernel y SGX se cruzaron
  todas en la demostración [2].
- La causa no es un error puntual sino una **optimización de rendimiento**
  (reenvío especulativo en `gather`) que llevaba **~9 años** en silicio desplegado,
  afectando a la mayor parte del parque Intel de servidores y nube [2][3].
- La mitigación de raíz existe (**microcódigo**), pero su **coste en rendimiento**
  (hasta ~50 %) crea una tensión real en entornos HPC/IA, donde algunos operadores
  podrían verse tentados a desactivarla —algo **desaconsejado** [2][5][6].
- Para aprender y exponer el mecanismo sin hardware vulnerable, un **simulador**
  como Crucible es adecuado y honesto, siempre que se explicite que **simula** la
  fuga y no la extrae del silicio (§11).
- Lección de diseño: las estructuras **compartidas** (VRF, LFB, *fill buffers*)
  necesitan *"cuidado extra"* —el propio autor advierte que otros fabricantes con
  SRAM compartida deberían revisarlo [2].

---

## 15. Glosario

- **AVX2 / AVX-512**: extensiones vectoriales de x86-64.
- **`gather` / `VPGATHER`**: instrucción que reúne elementos dispersos de memoria en
  un registro vectorial.
- **VRF (Vector Register File)**: banco de registros vectoriales interno.
- **Ventana transitoria**: intervalo de ejecución especulativa antes de descartar.
- **Flush+Reload**: canal lateral de caché basado en tiempos de acceso.
- **SMT / Hyper-Threading**: dos hilos lógicos compartiendo un núcleo físico.
- **MDS**: Microarchitectural Data Sampling (familia RIDL/ZombieLoad/Fallout).
- **SGX**: enclaves seguros de Intel.
- **Microcódigo**: firmware de bajo nivel de la CPU, actualizable.
- **GDS / GVI**: Gather Data Sampling / Gather Value Injection.

---

## 16. Fuentes

Las citas `[n]` se corresponden con la lista completa de [`FUENTES.md`](FUENTES.md).
Referencias principales:

- **[1]** CVE-2022-40982 — MITRE/NVD.
- **[2]** Daniel Moghimi, *Downfall* — sitio oficial `https://downfall.page/` (definición, FAQ, demos, afectados, mitigación, línea temporal).
- **[3]** Intel, lista consolidada de productos afectados.
- **[4]** Moghimi, *Downfall: Exploiting Speculative Data Gathering*, USENIX Security 2023.
- **[5]** Intel, aviso de seguridad **INTEL-SA-00828**.
- **[6]** Tom's Hardware / Phoronix — mediciones de rendimiento del parche.
- **[7]** Intel, Software Security Guidance — documentación técnica de Gather Data Sampling.
- **[8]** Crucible — *Retrofitting Commodity CPUs with Vulnerabilities via Transparent Software Emulation*, IEEE S&P 2026.

> Documento generado como complemento de `Hardware.pdf` para la asignatura/exposición
> sobre vulnerabilidades de hardware. Última actualización: 2026-11-28.
