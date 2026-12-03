# Guion de la exposición — Downfall (CVE-2022-40982)

**Grupo D · Vulnerabilidades Hardware (UMA)**
Ponentes: **Gabriela**, **Lara**, **Amelia**, **Nikhil**

> Cómo usarlo: no hay que leerlo palabra por palabra. Cada diapositiva trae 2–4
> frases de apoyo (lo mismo que está en las *notas del orador*, tecla **N** en la
> presentación HTML). Ensayad con cronómetro al menos una vez. Objetivo: **~17 min**
> + preguntas.

## Reparto y tiempos

| Ponente | Diapositivas | Parte | Tiempo aprox. |
| --- | --- | --- | --- |
| **Gabriela** | 1–6 | Introducción + fundamentos | ~4 min |
| **Lara** | 7–12 | Cómo funciona + a qué afecta | ~4 min |
| **Nikhil** | 13–19 | Modelo de amenaza, código y **demo en vivo** | ~5 min |
| **Amelia** | 20–24 | Mitigaciones, resultados y conclusiones | ~3,5 min |

Navegación: teclas **◂ ▸** (o espacio). **N** = notas del orador · **O** = índice ·
**F** = pantalla completa. El bloque actual aparece arriba a la derecha.

---

## GABRIELA — Introducción (diapositivas 1–6)

**Dp. 1 · Portada.** «Buenos días. Somos el Grupo D y vamos a hablar de **Downfall**,
una vulnerabilidad de hardware de 2023 que afectó a casi todos los procesadores
Intel vendidos entre 2015 y 2021. La descubrió Daniel Moghimi, de Google.»
*Gancho:* «Una pregunta rápida: ¿quién tiene un portátil con un Intel de esos años?
Si levantáis la mano… este ataque os afectaba. El monitor de la derecha es una
animación de lo que hace: un atacante robando una clave byte a byte.»

**Dp. 2 · Índice.** «Este es el recorrido: qué es y por qué importa, cómo funciona
por dentro, a qué afecta, el código y una demo en vivo, cómo se mitiga, nuestros
resultados y las conclusiones.»

**Dp. 3 · Trilogía.** «Downfall es la tercera entrega de una saga del mismo autor:
Meltdown en 2018, la familia MDS en 2019 y Downfall en 2023. El propio Moghimi dice
que, en esta trilogía, Downfall vuelve a derrotar todas las mitigaciones
anteriores.»

**Dp. 4 · Cifras.** «¿Por qué importa tanto? Por la cantidad de hardware: según el
autor, al menos nueve años de CPUs y más del 70 % del mercado de servidores.
Permite robar una clave AES en segundos, y el parche puede costar hasta un 50 % de
rendimiento. La idea de fondo: el aislamiento que imponen el sistema operativo o el
hipervisor **puede saltárselo el hardware**.»

**Dp. 5 · Especulación.** «Para entenderlo necesitamos dos piezas. La primera: la
**ejecución especulativa**. Ante una instrucción lenta, la CPU adivina y sigue. Si
acierta, gana tiempo; si falla, descarta el resultado… pero la huella en la caché
**no se borra**. Esa diferencia entre lo que el programa ve y lo que de verdad pasa
en el silicio es la raíz de todo.»

**Dp. 6 · Flush+Reload.** «La segunda pieza: cómo leer esa huella. Flush+Reload.
Vacío 256 líneas de caché, una por cada valor posible de un byte; el código secreto
toca una, y midiendo tiempos, la única rápida me delata el byte. Con estas dos
piezas ya se entiende el ataque. Te paso, Lara.»

> *Transición:* «Lara explica ahora la instrucción que falla y cómo se monta la
> fuga.»

---

## LARA — Cómo funciona y a qué afecta (diapositivas 7–12)

**Dp. 7 · gather.** «La instrucción culpable es **`gather`**, de AVX2 y AVX-512.
Sirve para cargar datos dispersos de memoria en un registro vectorial de una vez.
Por dentro es compleja: se parte en micro-operaciones que usan el banco de registros
vectoriales con buffers temporales. Ahí está el agujero. Y lo importante: **la
víctima ni siquiera usa `gather`**; basta con que sus datos pasen por esos buffers,
como al cifrar o al hacer un `memcpy`.»

**Dp. 8 · Mecanismo GDS.** «El ataque, de principio a fin: la víctima, en el hilo
hermano, cifra y deja su secreto en los registros compartidos. El atacante abre una
ventana transitoria, lanza `gather`, y en vez del dato correcto recibe un **valor
residual** de la víctima. Lo codifica en caché y lo recupera por tiempos.»

**Dp. 9 · Muestrear y votar.** «Un matiz clave: Downfall **no** permite decir
"léeme la dirección X". Es un ataque de **muestreo**: obtengo valores al azar de lo
que pasa por los buffers, repito miles de veces y **voto** el byte que más se
repite en cada posición. Así reconstruyo la clave.»

**Dp. 10 · GDS vs GVI.** «Hay una técnica hermana, **GVI**. La idea sería, en vez
de solo muestrear, inducir a la víctima a consumir un valor controlado durante su
especulación. Aviso honesto: las fuentes públicas la nombran pero no detallan su
mecanismo, así que esto es por analogía. La buena noticia es que el mismo
microcódigo corta las dos.»

**Dp. 11 · Mapa conceptual.** «Este esquema resume todo: especulación → ventana
transitoria → `gather` reenvía el valor residual → Flush+Reload → fuga del secreto.
Abajo, la víctima deja su dato en los buffers compartidos. Y en verde: el
microcódigo corta justo la flecha roja, el reenvío. Si os quedáis con una imagen,
que sea esta.»

**Dp. 12 · CPUs afectadas.** «¿A qué hardware afecta? Intel Core de 6.ª a 11.ª
generación y los Xeon de servidor. **No** afecta a Alder Lake ni posteriores, que
rediseñaron esto, ni figuran AMD o ARM. Te paso, Nikhil, para ver cómo se explota de
verdad.»

> *Transición:* «Visto el qué y el a quién, Nikhil enseña el modelo de amenaza, el
> código y la demo.»

---

## NIKHIL — Amenaza, código y demo en vivo (diapositivas 13–19)

**Dp. 13 · Modelo de amenaza.** «¿Quién puede atacar? Un atacante **local, sin
privilegios**, que ejecute código en el mismo núcleo físico que la víctima. Con eso
cruza fronteras entre procesos, entre máquinas virtuales, usuario-kernel e incluso
enclaves SGX. Fuera de alcance: el ataque puramente remoto; y desde el navegador es
posible en teoría pero no se ha demostrado.»

**Dp. 14 · Impacto.** «Qué se demostró de verdad: robo de claves AES de OpenSSL
entre usuarios en segundos, espionaje de caracteres, fuga del kernel de Linux y
desde enclaves SGX. Y el exploit completo se construyó en unas dos semanas.»

**Dp. 15–18 · El código (4 diapositivas).** *Ir rápido, son de apoyo.* «El código es
del framework **Crucible**; lo usamos y adaptamos, no es nuestro. Cuatro pasos:
(15) **Flush**, dejo el canal de caché en blanco; (16) **supresión del fallo**, para
que el acceso que va a fallar no mate el programa —en silicio real se usa Intel TSX—;
(17) **el corazón**, aquí `gather` me entrega el valor residual en `ymm2`; (18)
**Reload**, recorro las 256 líneas midiendo tiempos y la rápida es el byte. Todo
esto, en bucle, miles de veces.»

**Dp. 19 · Demo en vivo.** «Y ahora lo vemos funcionar.» *(Ver instrucciones de la
demo abajo.)* Al terminar: «Recordad: es una **simulación didáctica**; el valor se
modela por software, no se extrae del silicio. Amelia, ¿cómo se arregla esto?»

> *Transición:* «Con esto claro, Amelia cierra con las mitigaciones, nuestros
> resultados y las conclusiones.»

### Instrucciones de la demo (Nikhil)

1. **Antes de empezar la exposición**, ten ya abierto `simulador.html` en una
   pestaña del navegador (desde la carpeta del repo, para que carguen las fuentes).
   Así, si el enlace falla, tiras de la pestaña.
2. En la diapositiva 19, pulsa **«Abrir simulador (en vivo)»** (se abre en pestaña
   nueva).
3. Pulsa **F** (pantalla completa). Deja **Clave AES** y velocidad media.
   Pulsa **→** cinco veces para recorrer **una muestra fase a fase**; la columna
   izquierda resalta cada paso y su línea de código. Narra: «flush → la víctima
   deja su clave en el VRF → se abre la ventana transitoria → `gather` me da el
   residual → reload: un voto».
4. Pulsa **espacio** para lanzar el ataque completo: «esto, miles de veces». Señala
   el **mapa de caché**, la **votación** y la **clave** que se completa byte a byte.
5. Cuando lleve varios bytes, pulsa **M** (mitigación). Remata: «ahora todo es
   ruido, ningún byte domina, la clave **no** converge. Eso es lo que hace el
   parche.»
6. *(Opcional, si sobra tiempo)* pulsa **M** otra vez (quita la mitigación), **3**
   (secreto "Palabra") y **espacio**
   para enseñar que lee memoria distinta, no una constante. **C** muestra el código.
7. Vuelve a la pestaña de la presentación y continúa.
8. **Plan B** si no hay internet/fallan las fuentes: usad la animación de la propia
   diapositiva 19, o una captura/vídeo grabado del simulador.

---

## AMELIA — Mitigaciones, resultados y conclusiones (diapositivas 20–24)

**Dp. 20 · Mitigaciones.** «¿Cómo se arregla? Intel sacó en agosto de 2023 una
actualización de **microcódigo** que bloquea el reenvío transitorio de `gather`; es
lo único que ataca la raíz. ¿El coste? Hasta un 50 % según Intel, y entre un 11 y un
39 % en las pruebas de Phoronix, pero solo en cargas que usan `gather`. Desactivarlo
es mala idea, porque hasta un `memcpy` mueve datos por esos registros. Quitar
Hyper-Threading ayuda, pero no basta.»

**Dp. 21 · Resultados.** «Nuestros resultados vienen del simulador Crucible. Al
cambiar el secreto de la víctima cambia el byte recuperado, los dos por encima del
99 %, lo que prueba que se lee memoria real y no una constante. Y abajo, el
**control negativo**: comprobar que cuando el ataque no debería funcionar, no
funciona. Con la víctima parada, el secreto no aparece ni una vez en más de 35 000
lecturas; solo sale `00`, el buffer vacío. Con la mitigación activa no llega nada,
solo ruido. Así descartamos que salga por casualidad. Ojo: nuestro equipo de
referencia es un Meteor Lake, que **no** es vulnerable, así que esto demuestra el
**mecanismo**, no una fuga de silicio.»

**Dp. 22 · Divulgación.** «La divulgación fue responsable: Moghimi avisó a Intel en
agosto de 2022 y hubo casi un año de embargo. En agosto de 2023 se publicó todo a la
vez: el aviso de Intel, el microcódigo y las charlas de Black Hat y USENIX.»

**Dp. 23 · Familia.** «Para situarlo: Spectre ataca la predicción de saltos;
Meltdown, la caché L1; MDS, los buffers internos; y Downfall, los registros
vectoriales vía `gather`. Es un MDS de nueva generación. Y por eso hizo falta
microcódigo nuevo: las defensas anteriores no cubrían esos registros.»

**Dp. 24 · Cierre.** «En resumen: el hardware puede anular el aislamiento del
software; la causa fue una optimización que llevaba años ahí; la mitigación existe
pero cuesta rendimiento; y para aprenderlo sin CPU vulnerable, un simulador honesto
es ideal. Gracias. ¿Alguna pregunta?»

---

## Preguntas probables (y quién responde)

- **¿Por qué no afecta a AMD o ARM?** → *Lara.* No figuran en el aviso de Intel; es
  un fallo de implementación de Intel. La web oficial no detalla el motivo; lo
  honesto es decir eso y no inventar.
- **¿En qué se diferencia de Spectre/Meltdown?** → *Lara/Amelia.* Fuente de la fuga:
  Spectre = predicción de saltos; Meltdown = caché L1; Downfall = registros
  vectoriales vía `gather` (ver diapositiva 23).
- **¿La demo es real?** → *Nikhil.* No: es una simulación del mecanismo (Crucible);
  el valor se modela por software y nuestra CPU no es vulnerable.
- **¿Por qué cuesta tanto rendimiento el parche?** → *Amelia.* Añade una
  serialización tras `gather`; solo se nota si la carga usa mucho `gather` (HPC,
  IA).
- **¿Cómo sabéis que el byte no sale por casualidad?** → *Nikhil.* Por el control
  negativo (dp. 21). Probar con `0x3d` además de `0xca` no lo es: es otra prueba en
  la que el ataque funciona. El control es parar la víctima o activar la mitigación
  simulada: entonces el secreto sale 0 veces (de 35 211 y de 105 lecturas). Con la
  víctima parada domina `00`, que es el buffer vacío, no el secreto.
- **¿Lo habéis probado en una máquina afectada?** → *Nikhil/Amelia.* Según lo que os
  salga con los scripts; si ninguna lo es, decidlo claramente (mecanismo +
  inventario de estado, sin medida de coste propia).
- **¿Se puede explotar desde el navegador?** → *Nikhil.* En teoría sí, pero no se ha
  demostrado; requiere investigación adicional.

## Checklist del día

- [ ] Portátil con el **repo descargado** (para que carguen `simulador.html` y las
  fuentes de la carpeta `fonts/`).
- [ ] `simulador.html` **ya abierto** en una pestaña, probado antes.
- [ ] Presentación en **pantalla completa** (tecla **F**); notas del orador con **N**.
- [ ] Repasar el **control negativo** de la dp. 21: os lo pueden preguntar.
- [ ] Un **plan B** para la demo (captura o vídeo) por si falla la red.
- [ ] Ensayo con cronómetro: repartid para no pasaros del tiempo.
