# RASTRO-HEADER

**Análisis forense de cabeceras de correo electrónico para investigación de ciberinteligencia y cibercrimen.**

🔗 **Demo en vivo:** https://s3gad3.github.io/rastro-header/

Parte de la serie de herramientas OSINT **[RASTRO](https://github.com/s3gad3)** — utilidades ligeras, sin dependencias de servidor, pensadas para investigadores.

---

## ¿Qué hace?

Pegas la cabecera técnica completa de un correo (`Mostrar original` / `Ver origen`) y la herramienta:

- Valida **SPF, DKIM y DMARC** y explica el resultado en lenguaje llano.
- Reconstruye la **ruta SMTP** (cadena de `Received`) en orden cronológico.
- Detecta **anomalías e indicios de suplantación**: desalineación From / Reply-To / Return-Path, nombre visible que oculta otra dirección de correo, Reply-To hacia webmail gratuito, incoherencias cronológicas entre saltos (posible manipulación manual de cabeceras), fallos de autenticación, etc.
- Extrae **IPs (IPv4/IPv6), dominios y direcciones de correo** como indicadores para pivotar.
- Genera un **grafo interactivo** de la infraestructura del envío (remitente, dominios, saltos, IPs).
- Ofrece **accesos directos a fuentes OSINT** (VirusTotal, AbuseIPDB, Shodan, Censys, crt.sh, urlscan.io) ya construidos sobre los indicadores detectados.
- Redacta un **resumen interpretativo en lenguaje natural**, con veredicto de prioridad y próximos pasos de investigación sugeridos.
- Exporta un **informe técnico completo** (TXT / JSON / portapapeles) listo para adjuntar al expediente.

## Privacidad

100% **client-side**. La cabecera pegada se procesa por completo en el navegador del usuario mediante JavaScript; no se envía a ningún servidor ni se almacena. Los pivotes OSINT solo consultan fuentes externas cuando el investigador pulsa un enlace de forma explícita.

## Uso

1. Abre la herramienta (ver demo arriba, o `index.html` en local — no requiere instalación ni build).
2. En tu cliente de correo, abre el mensaje sospechoso y selecciona **"Mostrar original"** / **"Ver código fuente"** / **"View source"** (Gmail, Outlook, etc.).
3. Copia la cabecera completa y pégala en el panel **01 · Cabecera original**.
4. Pulsa **Analizar cabecera**.
5. Revisa en orden:
   - **02 · Datos clave** — lectura rápida en lenguaje llano.
   - **03-09** — identidad, autenticación, anomalías, ruta SMTP, grafo, indicadores, pivotes OSINT.
   - **10 · Resumen para el investigador** — interpretación narrativa y recomendaciones.
   - **11 · Informe técnico completo** — exportable en TXT/JSON.

Puedes usar el botón **Cargar ejemplo** para ver un caso simulado de suplantación de facturación sin necesidad de una cabecera real.

## Limitaciones y aviso

- Es una herramienta de **apoyo a la investigación**, no un dictamen pericial: el motor aplica reglas heurísticas locales sobre lo que aparece literalmente en la cabecera pegada.
- Una puntuación de anomalías alta es un **indicio para priorizar**, no una prueba de phishing/fraude por sí sola.
- No sustituye la corroboración con fuentes independientes, el contraste con el proveedor de correo, ni el criterio del investigador.
- El análisis de saltos `Received` y la detección de incoherencias cronológicas dependen de que la cabecera se haya pegado completa y sin recortes.

## Licencia

Pendiente de definir. Uso interno autorizado para investigación de ciberinteligencia y cibercrimen.

---

**OSINT S3GAD3** · RASTRO series · Herramienta de procesamiento 100% local
