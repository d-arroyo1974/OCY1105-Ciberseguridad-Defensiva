# OCY1105 · Ciberseguridad Defensiva — Portal Web Interactivo

Portal educativo interactivo estilo consola SOC / Blue Team para la asignatura **OCY1105 Ciberseguridad Defensiva** de **Duoc UC**. Todos los módulos están desarrollados en HTML5, CSS3 y JavaScript Vanilla autocontenidos, con manejo de estado en memoria y total compatibilidad con GitHub Pages y bloques *Insertar código* de Google Sites.

> **Autor y Docente:** Mgs. Dennis Arroyo Marín — Escuela de Informática y Telecomunicaciones, Duoc UC.

## Estructura del Portal

| Archivo | Experiencia de Aprendizaje | Contenidos y Laboratorios Interactivos |
| --- | --- | --- |
| `index.html` | **Portal Principal Unificado** | Acceso directo a EA1, EA2 y EA3 + buscador rápido de temas, herramientas y casos. |
| `ea1_ocy1105.html` | **EA1: Fundamentos de la Ciberseguridad Defensiva** (Semanas 1–4) | Clasificador de controles de seguridad, Stepper SOC de 5 etapas, Calculadora SLE/ARO/ALE (caso *NetChile*), Visor del Playbook de Ransomware y Autoevaluación EP1. |
| `ea2_ocy1105.html` | **EA2: Forense Digital y Respuesta a Incidentes** (Semanas 6–9) | Simulador de Orden de Volatilidad y Cadena de Custodia, Consola Simulada PCAP (`tshark`/`tcpdump`), Checklist/Simulador de Laboratorio de Malware (formato PE y sandbox CTI), Buscador DFIR Windows/Linux y Autoevaluación EP2. |
| `ea3_ocy1105.html` | **EA3: Monitoreo y Detección Proactiva de Amenazas Cibernéticas** (Semanas 11–14) | Simulador OSINT (caso *FormatC Ltda.*), Correlacionador y Clasificador de Logs (Host vs. Red), Explorador SIEM y Módulos Wazuh, Laboratorio de Integración Suricata → Wazuh (`eve.json`, `jq`, `ossec.conf`) y Autoevaluación EP3. |
| `presentaciones/index.html` | **Presentaciones Interactivas de Clases** (12 semanas · 174 láminas) | Portal estudiantil sanitizado con las 12 presentaciones animadas paso a paso (`presentaciones/EA1/`, `EA2/`, `EA3/`), guion narrativo breve (`G`), temario (`M`) e hitos evaluativos (Sem 5, 10 y 15). |
| `plataformas/plataforma_interactiva_ea1.html` | **Plataforma de Estudio EA1** (Semanas 1–4) | Esquemas SVG, Triaje SOC N1, Calculadora SLE/ARO/ALE, Playbook de Ransomware y autoevaluación de 10 preguntas. |
| `plataformas/simulador_analista_soc_ea1.html` | **Simulador de Analista SOC Blue Team EA1** (Caso *NetChile SPA*) | 12 misiones en 4 niveles (Tríada CIA, SOC, SLE/ARO/ALE, Playbooks) con barra de postura defensiva, diagnóstico del syllabus y certificado. |
| `plataformas/plataforma_interactiva_ea2.html` | **Plataforma de Estudio EA2** (Semanas 6–9) | Forense Digital (Kali), Evidencias de Red (`tshark`/`tcpdump`), Análisis de Malware, Respuesta a Incidentes y autoevaluación de 10 preguntas. |
| `plataformas/simulador_analista_soc_dfir.html` | **Simulador de Analista SOC/DFIR EA2** (Caso *TiburonsINC SPA*) | 11 misiones secuenciales con control de integridad forense, diagnóstico del syllabus y certificado descargable. |
| `plataformas/plataforma_interactiva_ea3.html` | **Plataforma de Estudio EA3** (Semanas 11–14) | Comandos reales (`recon-ng`, Google Dorks, `grep/cut/sort/uniq`, `wazuh-install.sh`, `suricata-update`, `jq`), 4 simuladores de consola y autoevaluación de 10 preguntas. |
| `plataformas/simulador_analista_soc_ea3.html` | **Simulador de Analista SOC Detección Proactiva EA3** (Caso *FormatC Ltda.*) | 12 misiones en 4 niveles (OSINT/TOR, Logs CLI, Wazuh SIEM, Suricata + `jq`) con barra de visibilidad OPSEC, diagnóstico y certificado. |

## Características Técnicas

- **100% autocontenido:** sin dependencias externas, fuentes remotas ni CDNs que puedan ser bloqueados por políticas CSP.
- **Compatible con iframes sandbox (Google Sites):** sin uso de `localStorage` ni `sessionStorage`; todo el estado se gestiona en memoria.
- **Diseño responsivo unificado:** estética oscura Blue Team (`#0b1120`, `#111827`, `#38bdf8`, `#22c55e`, `#f59e0b`, `#ef4444`) adaptable a escritorio, tablet y móvil.
