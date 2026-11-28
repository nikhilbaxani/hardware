# Fuentes y bibliografía — Downfall (CVE-2022-40982)

Documentación consultada para [`documentacion.md`](documentacion.md), la
presentación y el simulador. La notación `[n]` se usa a lo largo del trabajo.
Fecha de consulta: **noviembre de 2026**.

---

## Referencias citadas

**[1] CVE-2022-40982 — MITRE / NVD.**
Registro oficial de la vulnerabilidad. Severidad **CVSS 6.5 (Medium)**.
- MITRE: <https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2022-40982>
- NVD: <https://nvd.nist.gov/vuln/detail/CVE-2022-40982>

**[2] Daniel Moghimi — Sitio oficial de Downfall.**
Fuente primaria divulgativa: definición, FAQ, demos en vídeo (robo de claves AES,
fuga desde el kernel de Linux, espionaje de caracteres), procesadores afectados,
mitigación, impacto y línea temporal.
- <https://downfall.page/>

**[3] Intel — Lista consolidada de productos afectados (CPU model).**
Tabla oficial, mantenida y actualizada, de los modelos afectados por cada aviso.
- <https://www.intel.com/content/www/us/en/developer/topic-technology/software-security-guidance/processors-affected-consolidated-product-cpu-model.html>

**[4] Daniel Moghimi — *Downfall: Exploiting Speculative Data Gathering*.**
Artículo académico. 32.º USENIX Security Symposium (USENIX Security 2023).
- Presentación/USENIX: <https://www.usenix.org/conference/usenixsecurity23/presentation/moghimi>
- PDF (sitio oficial): <https://downfall.page/media/downfall.pdf>

```bibtex
@inproceedings{moghimi2023downfall,
  title     = {{Downfall}: Exploiting Speculative Data Gathering},
  author    = {Moghimi, Daniel},
  booktitle = {32nd USENIX Security Symposium (USENIX Security 2023)},
  year      = {2023}
}
```
> Nota: el sitio oficial imprime *"32th"*; la forma correcta es **32nd**.

**[5] Intel — Aviso de seguridad INTEL-SA-00828 (Gather Data Sampling).**
Aviso del fabricante, mitigación por microcódigo y guía de impacto.
- <https://www.intel.com/content/www/us/en/security-center/advisory/intel-sa-00828.html>

**[6] Tom's Hardware / Phoronix — Impacto de rendimiento del parche.**
Mediciones independientes del coste de la mitigación (hasta ~39 % en pruebas;
Intel declara hasta 50 %).
- Tom's Hardware: <https://www.tomshardware.com/news/intel-downfall-mitigations-performance>
- Phoronix (benchmarks): <https://www.phoronix.com/review/downfall-gather>

**[7] Intel — Software Security Guidance: Gather Data Sampling (documentación técnica).**
Descripción técnica del fallo y de la mitigación (`GDS_MITG`).
- <https://www.intel.com/content/www/us/en/developer/articles/technical/software-security-guidance/technical-documentation/gather-data-sampling.html>

**[8] Crucible — *Retrofitting Commodity CPUs with Vulnerabilities via Transparent Software Emulation*.**
Artefacto y artículo del simulador usado en este laboratorio. IEEE S&P 2026.
- PDF: <https://misc0110.net/files/crucible_sp26.pdf>
- Artefacto (Zenodo): <https://doi.org/10.5281/zenodo.19498819>

---

## Material del propio repositorio (laboratorio)

- `Hardware.pdf` — informe de partida (termina en §2.4; este trabajo lo completa).
- [`../README.md`](../README.md) — descripción de Crucible y sus demos.
- [`../LABORATORIO.md`](../LABORATORIO.md) — cómo compilar y ejecutar el lab en Linux.
- [`../lab/DOWNFALL-VICTIM.md`](../lab/DOWNFALL-VICTIM.md) — Downfall con víctima real (PIN), evidencia y mecanismo.
- `../demos/mds/downfall.c` — demo del atacante (Flush+Reload + `vpgatherdd`).
- `../src/leakage_source.c` — `leak_gather()` / `probe_gds()` (modelo de fuga simulada).
- `../lab/victim_vec.c` — víctima con carga vectorial del secreto.

---

## Lecturas de contexto (familia de ataques transitorios)

- **Meltdown** (Lipp et al., USENIX Security 2018) — <https://meltdownattack.com/>
- **Spectre** (Kocher et al., IEEE S&P 2019) — <https://spectreattack.com/>
- **RIDL / Fallout / ZombieLoad (MDS)** (2019) — <https://mdsattacks.com/>, <https://zombieloadattack.com/>
- **LVI — Load Value Injection** (Van Bulck et al., 2020) — <https://lviattack.eu/> (base conceptual de GVI)

---

## Aviso

Todo el material anterior es **público** y describe una vulnerabilidad **divulgada
y mitigada en 2023**. Este trabajo tiene fines **educativos** (asignatura de
seguridad / análisis de vulnerabilidades de hardware). El componente práctico usa
**Crucible**, que **simula** la fuga por software y **no** extrae datos del silicio;
el equipo de referencia ni siquiera pertenece a las generaciones afectadas. No se
incluye ni se enlaza ningún exploit funcional contra hardware vulnerable real más
allá de los fragmentos didácticos del propio laboratorio.
