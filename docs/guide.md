# ARA 2606 — Meteorologist · Volcanoes: Detailed Usage Guide

![ARA 2606 banner](banner.svg)

## English

### Purpose
ARA 2606 is a local-first, trilingual (EN/PT/ES) earth & climate agent for a **meteorologist** working with volcanoes. It helps turn weather observations into ash-dispersion awareness, fieldwork windows, and clear briefings — entirely in the browser, no account, no server. Open `index.html` or the GitHub Pages site, pick a language, and keep working offline.

### Daily workflow
1. **Start with official sources.** Check the volcanological observatory bulletin, aviation ash advisories (VAAC), and the national weather service. This agent organises your notes; it never replaces official warnings.
2. **Record the profile:** surface wind, winds aloft at plume height, temperature inversion, humidity, pressure trend, and precipitation. A plume rising into a strong jet behaves very differently from one trapped under an inversion.
3. **Ash dispersion sketch:** note plume height, eruptive column behaviour, and wind shear. Mark which communities, roads, airports, and water catchments lie downwind at each level — low-level ash and high-level ash can travel in opposite directions.
4. **Fieldwork window:** combine gas, visibility, lightning, and rain-on-ash lahar risk into a go / no-go note with explicit thresholds and a review time.

### Briefing others
Write the headline first (what changed), then impacts by place and time, then uncertainty. Switch the interface to PT or ES for local teams, keeping numbers, units, and place names identical across languages. Archive each briefing with its observation time so later verification is honest.

### Verification
Compare forecast ashfall areas and wind shifts against reports, satellite imagery, and rain gauges. Log hits and misses; run `node tests/run.mjs` to confirm the page keeps EN/PT/ES parity and volcano content.

### Safety note
Volcanic gases and ash are health hazards. Follow official air-quality guidance, use fit-tested respirators where advised, and never enter exclusion zones for an observation.

---

## Português (pt-BR)

### Finalidade
O ARA 2606 é um agente de terra e clima local-first e trilíngue (EN/PT/ES) para um **meteorologista** que trabalha com vulcões. Ele ajuda a transformar observações do tempo em consciência de dispersão de cinzas, janelas de trabalho de campo e briefings claros — tudo no navegador, sem conta e sem servidor. Abra `index.html` ou o site no GitHub Pages, escolha o idioma e continue offline.

### Rotina diária
1. **Comece pelas fontes oficiais.** Consulte o boletim do observatório vulcanológico, avisos de cinza para aviação (VAAC) e o serviço nacional de meteorologia. Este agente organiza suas notas; nunca substitui avisos oficiais.
2. **Registre o perfil:** vento à superfície, ventos em altitude na altura da pluma, inversão térmica, umidade, tendência de pressão e precipitação. Uma pluma que sobe até um jato forte se comporta de forma bem diferente de uma presa sob inversão.
3. **Esboço de dispersão de cinzas:** anote altura da pluma, comportamento da coluna eruptiva e cisalhamento do vento. Marque quais comunidades, estradas, aeroportos e captações de água estão a sotavento em cada nível — cinza baixa e cinza alta podem viajar em direções opostas.
4. **Janela de campo:** combine gás, visibilidade, raios e risco de lahar por chuva sobre cinza numa nota de ir / não ir com limites explícitos e horário de revisão.

### Briefing para outras pessoas
Escreva primeiro a manchete (o que mudou), depois impactos por lugar e hora, e então a incerteza. Alterne a interface para PT ou ES para equipes locais, mantendo números, unidades e nomes de lugares idênticos entre idiomas. Arquive cada briefing com seu horário de observação.

### Verificação
Compare áreas previstas de queda de cinza e mudanças de vento com relatos, imagens de satélite e pluviômetros. Registre acertos e erros; rode `node tests/run.mjs` para confirmar a paridade EN/PT/ES e o conteúdo vulcânico.

### Nota de segurança
Gases e cinzas vulcânicas são riscos à saúde. Siga a orientação oficial de qualidade do ar, use respiradores ajustados quando recomendado e nunca entre em zonas de exclusão por uma observação.

---

## Español

### Propósito
ARA 2606 es un agente de tierra y clima local-first y trilingüe (EN/PT/ES) para un **meteorólogo** que trabaja con volcanes. Ayuda a convertir observaciones meteorológicas en conciencia de dispersión de ceniza, ventanas de trabajo de campo y briefings claros, todo en el navegador, sin cuenta ni servidor. Abre `index.html` o el sitio de GitHub Pages, elige idioma y sigue sin conexión.

### Rutina diaria
1. **Empieza por las fuentes oficiales.** Consulta el boletín del observatorio vulcanológico, avisos de ceniza para aviación (VAAC) y el servicio nacional de meteorología. Este agente organiza tus notas; nunca sustituye avisos oficiales.
2. **Registra el perfil:** viento en superficie, vientos en altura a la altura de la columna, inversión térmica, humedad, tendencia de presión y precipitación. Una columna que sube hasta un chorro fuerte se comporta muy distinto de una atrapada bajo una inversión.
3. **Esquema de dispersión de ceniza:** anota altura de la columna, comportamiento eruptivo y cizalladura del viento. Marca qué comunidades, carreteras, aeropuertos y captaciones de agua están a sotavento en cada nivel: la ceniza baja y la alta pueden viajar en direcciones opuestas.
4. **Ventana de campo:** combina gas, visibilidad, rayos y riesgo de lahar por lluvia sobre ceniza en una nota de ir / no ir con umbrales explícitos y hora de revisión.

### Briefing para otros
Escribe primero el titular (qué cambió), luego impactos por lugar y hora, y después la incertidumbre. Cambia la interfaz a PT o ES para equipos locales, manteniendo números, unidades y topónimos idénticos entre idiomas. Archiva cada briefing con su hora de observación.

### Verificación
Compara áreas previstas de caída de ceniza y cambios de viento con informes, imágenes satelitales y pluviómetros. Registra aciertos y errores; ejecuta `node tests/run.mjs` para confirmar la paridad EN/PT/ES y el contenido volcánico.

### Nota de seguridad
Los gases y la ceniza volcánicos son riesgos para la salud. Sigue la guía oficial de calidad del aire, usa respiradores ajustados cuando se recomiende y nunca entres en zonas de exclusión por una observación.
