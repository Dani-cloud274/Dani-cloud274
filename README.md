# Daniel Fernández

**IT Support & Systems · Cloud & Cybersecurity**

Soy un profesional de TI con experiencia en soporte, sistemas Microsoft, identidad y entornos corporativos. Estoy orientando mi carrera hacia Cloud y ciberseguridad, combinando esa experiencia con laboratorios prácticos de infraestructura, análisis de eventos y automatización.

En este perfil comparto proyectos con documentación, decisiones técnicas y evidencias de lo que he comprobado en cada entorno.

## Áreas de trabajo y aprendizaje

| Área | Tecnologías y herramientas |
| --- | --- |
| Sistemas e identidad | Windows, Windows Server, Active Directory, Microsoft 365, Entra ID y Citrix. |
| Operaciones de seguridad | Wazuh, Stellar Cyber y Microsoft Defender for Endpoint. |
| Infraestructura de laboratorio | Linux, redes, VirtualBox, Docker y Docker Compose. |
| Automatización | PowerShell, Python, n8n, REST APIs, JSON y MariaDB. |
| Formación cloud | Fundamentos de Oracle Cloud Infrastructure y Microsoft Azure. |

## Proyecto principal: SOC-LAB

Laboratorio local de seguridad que conecta la detección de cambios en un endpoint Debian con un flujo de revisión y respuesta controlada por un analista.

- **Detección:** Wazuh supervisa cambios de archivos mediante FIM.
- **Registro:** n8n valida las alertas y las guarda en MariaDB, conservando los identificadores y controlando los duplicados.
- **Decisión humana:** un panel permite revisar la evidencia y aprobar o rechazar la contención con un motivo e historial.
- **Respuesta temporal:** un ejecutor comprueba la vigencia y el uso único de la aprobación antes de tramitar el aislamiento del segmento del laboratorio durante 60 segundos.
- **Consulta asistida:** un servidor MCP permite consultar incidentes e historial desde Codex con herramientas de solo lectura.

El proyecto incluye código, diagramas, una memoria técnica y evidencias de contención, recuperación, caducidad, uso único y restauración SQL. Su alcance es un laboratorio local con un endpoint; las limitaciones se documentan junto a los resultados.

## HSM-LAB · Firma digital y verificación

[Repositorio](https://github.com/Dani-cloud274/HSM-LAB) · [Memoria técnica (PDF)](https://github.com/Dani-cloud274/HSM-LAB/blob/main/docs/HSM-LAB-Memoria-Tecnica.pdf)

Laboratorio de criptografía aplicada. Firmé un archivo en Debian con una clave RSA
generada en SoftHSM mediante PKCS#11. Desde Windows, automaticé con PowerShell
la comprobación con OpenSSL: el archivo original se valida y la copia modificada
se rechaza.

## Portfolio

[Portfolio personal — código fuente](https://github.com/Dani-cloud274/portfolio-daniel-fernandez)

Web desarrollada con React y Vite para presentar mi trayectoria, tecnologías y proyectos.

## Formación

- Técnico Superior en Administración de Sistemas Informáticos en Red (ASIR).
- Técnico Superior en Desarrollo de Aplicaciones Multiplataforma (DAM).
- Oracle Cloud Infrastructure Foundations Associate, obtenida en 2025.

Mi objetivo es seguir avanzando hacia la administración y seguridad de entornos cloud, apoyándome en sistemas, identidad y automatización.
