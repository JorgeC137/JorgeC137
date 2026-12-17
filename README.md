# ¡Hola! Soy Jorge Carrillo 👋

Técnico laboral en Mantenimiento y Conectividad de Equipos de Cómputo, 
actualmente en formación y con experiencia práctica en soporte IT, 
administración de sistemas y despliegue de software bajo normativa 
de seguridad ISO 27001. Desde junio de 2026 hago mi contrato de 
aprendizaje en el área de IT de una empresa fintech.

## 🛠️ Habilidades técnicas

- **Sistemas operativos**: Linux (Ubuntu, WSL2), Windows, macOS — 
  configuración de entorno (Zsh, pyenv, entornos virtuales)
- **Lenguajes**: Python (fundamentos, programación orientada a objetos, 
  módulos `logging` y `argparse`, pruebas con `pytest`)
- **Nube**: AWS — consulta de CloudWatch Logs y Logs Insights con `boto3`; 
  acceso con inicio de sesión único (SSO) y roles IAM de solo lectura
- **Control de versiones**: Git, GitHub y GitLab (ramas y merge requests 
  con revisión de código)
- **Mantenimiento de hardware**: diagnóstico, limpieza, mantenimiento 
  preventivo y correctivo, cambio de pasta térmica, diagnóstico UEFI, 
  formateo e instalación de sistemas operativos
- **Seguridad y monitoreo (ISO 27001)**:
  - Despliegue de **Wazuh** (SIEM/XDR) con auto-detección e 
    integración de **osquery** para inspección de estado del sistema
  - Instalación de **Sysmon** (vía PowerShell) en entornos Windows
  - Configuración de la integración Sysmon–Wazuh mediante edición 
    de reglas en `ossec.conf`
  - Gestión de dispositivos multiplataforma vía **Microsoft Intune** 
    (Windows, macOS, Linux/Ubuntu)
  - Despliegue y verificación del cliente de **Cloudflare One**, y su 
    retiro de los equipos en los offboardings
  - Despliegue de soluciones antivirus corporativas
- **Gestión de servicios de TI**: atención de tickets en Jira con registro 
  de gestión del cambio (riesgo, impacto, probabilidad y plan de rollback)
- **Documentación y gestión del conocimiento**: auditoría y mantenimiento
  de documentación técnica interna (Confluence) — detección y corrección
  de enlaces rotos, contenido duplicado e inconsistencias, identificación
  de riesgos de seguridad en documentación (credenciales expuestas);
  control de versiones y changelog formal de cada actualización;
  documentación de procedimientos (fuentes, plan, pasos, ejecución y
  checklist de validación) y guías de uso de aplicaciones en inglés

## 💼 Experiencia práctica

### 🔧 Recuperación de 3 portátiles dados por dañados (dic. 2026)

Por iniciativa propia revisé tres Lenovo ThinkPad E495 que estaban
reportados como dañados desde antes de mi llegada a la empresa (pantalla
que se apagaba al cargar la batería o que no daba imagen). Hice mi propio
diagnóstico y los tres pasaron del listado de equipos dañados al de
equipos disponibles.

- **Diagnóstico**: el problema no estaba en el circuito de carga, como
  decía el reporte original, sino en la ranura de memoria RAM; con el
  módulo en la otra ranura, los equipos superaron pruebas de golpes leves
  y el diagnóstico UEFI de Lenovo con prueba de estrés
- **Mantenimiento**: cambio de pasta térmica y limpieza de ventiladores
- **Software**: instalación limpia de Windows 11 Pro y actualización de
  BIOS y drivers (Lenovo Vantage y Windows Update)
- **Solución de fallas**: análisis de pantallazos azules (minidumps) que
  apuntaban a un driver de audio antiguo, y corrección de un error de
  driver sin firma verificable (código 52) con el driver oficial de Lenovo
- **Batería**: revisión de capacidad y ciclos, y configuración del umbral
  de carga para alargar su vida útil
- **Documentación**: actualización de la hoja de vida de cada equipo y
  registro del caso en la base de conocimiento interna

### 🐍 Script en Python para consultar logs de AWS CloudWatch (2026, en curso)

Herramienta de línea de comandos para leer y filtrar desde la terminal
los logs de varias cuentas de AWS.

- Filtros por grupo de logs, texto a incluir o excluir (sin distinguir
  mayúsculas), rango de fechas o "desde hace X horas", y seguimiento en vivo
- Dos modos de consulta: CloudWatch Logs Insights y búsqueda directa de
  eventos, con `boto3` y `argparse`
- Reporte de grupos de logs sin política de retención, como insumo para
  reducir costos de almacenamiento
- Salida organizada con el módulo `logging`: resultados por stdout y
  mensajes de diagnóstico por stderr
- Pruebas automatizadas con `pytest` usando clientes de AWS simulados
- Código revisado por mi jefe mediante merge request en GitLab;
  actualmente desarrollo una versión 2 modular

### 🖥️ Gestión de equipos y seguridad de endpoints (jun.–dic. 2026)

- Alistamiento de equipos para nuevos colaboradores (formateo, instalación
  de herramientas de seguridad e inscripción en Microsoft Intune) y
  participación en onboardings remotos y offboardings
- Revisión del estado de Intune (inscripción, cumplimiento y última
  sincronización) y de los agentes de seguridad en equipos de usuarios,
  con informe de hallazgos para el área de seguridad
- Solución de fallas de inscripción en Intune: perfiles MDM antiguos que
  la bloqueaban en macOS y una versión de Ubuntu no soportada
  (reinstalación con la versión LTS)
- Pruebas de cumplimiento de equipos Linux en Intune, hasta dejar conformes
  todos los equipos Linux de la empresa

## 📚 Formación adicional

- Configuración y entorno en Linux — Platzi
- Git y GitHub — Platzi
- Fundamentos de Python — Platzi
- Python orientado a objetos — Platzi
- Claude 101 — Anthropic Academy

## 📂 Proyectos destacados

- 🔧 [linux-dev-environment](https://github.com/JorgeC137/linux-dev-environment) — Configuración de mi entorno de desarrollo Linux
- ☕ [Maquina-de-cafe](https://github.com/JorgeC137/Maquina-de-cafe) — Proyecto final del curso de Python
- 📚 [Biblioteca](https://github.com/JorgeC137/Biblioteca) — Proyecto de Python orientado a objetos
- 🐍 [Fundamentos-Python-Platzi](https://github.com/JorgeC137/Fundamentos-Python-Platzi) — Ejercicios del curso de Python
- 🌐 [primer-pagina](https://github.com/JorgeC137/primer-pagina) — Primer proyecto web (HTML, CSS, PHP)

📍 Bogotá, Colombia
