<div align="center">

# 🎯 BugBounty Toolkit — Windows Edition

**Herramienta todo-en-uno de reconocimiento para bug bounty y pentesting autorizado.**

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Plataforma](https://img.shields.io/badge/plataforma-Windows-0078D6)
![Uso](https://img.shields.io/badge/uso-solo%20con%20autorización-red)
![Licencia](https://img.shields.io/badge/licencia-MIT-green)

</div>

---

## ⚠️ Aviso legal e importante

> Esta herramienta realiza **enumeración de subdominios, escaneo de puertos, análisis de cabeceras HTTP y capturas de pantalla** de un dominio objetivo.
>
> **Úsala ÚNICAMENTE en dominios de tu propiedad o sobre los que tengas autorización explícita y por escrito** (programa de bug bounty, contrato de pentesting, etc.). Escanear sistemas de terceros sin permiso puede constituir un delito en la mayoría de los países. El autor y los colaboradores de este repositorio no se hacen responsables del uso indebido de esta herramienta.

## 📑 Tabla de contenido

- [Descripción](#-descripción)
- [Características](#-características)
- [Tecnologías](#-tecnologías)
- [Requisitos previos](#-requisitos-previos)
- [Instalación](#-instalación)
- [Uso](#-uso)
- [Qué hace internamente](#-qué-hace-internamente)
- [Roadmap](#-roadmap)
- [Contribuir](#-contribuir)
- [Licencia](#-licencia)
- [Autor](#-autor)

## 📖 Descripción

**BugBounty Toolkit** es un script en Python pensado para la fase de **reconocimiento (recon)** dentro de un flujo de trabajo de bug bounty o pentesting. A partir de un dominio objetivo, automatiza en un solo paso:

- Resolución de IP
- Enumeración de subdominios
- Escaneo de puertos comunes
- Análisis de cabeceras HTTP y detección de WAF
- Captura de pantalla del sitio con Chrome headless

Todo el proceso corre de forma secuencial y muestra los resultados en consola con salida a color.

## ✨ Características

- 🌐 **Resolución de dominio**: obtiene la IP del objetivo antes de iniciar el escaneo.
- 🔎 **Enumeración de subdominios**: descarga automáticamente una wordlist pública ([SecLists](https://github.com/danielmiessler/SecLists)) y prueba hasta 3000 subdominios en paralelo mediante resolución DNS multihilo.
- 🚪 **Escaneo de puertos comunes**: verifica el estado de 16 puertos típicos (HTTP, HTTPS, SSH, FTP, bases de datos como MySQL/MongoDB, etc.) e identifica el servicio asociado.
- 📋 **Análisis de cabeceras HTTP**: revisa código de estado, cabeceras relevantes (`Server`, `X-Powered-By`, `X-Frame-Options`, `Content-Security-Policy`) y detecta si el sitio está detrás de un WAF conocido (Cloudflare, CloudFront, Akamai, Incapsula).
- 📸 **Captura de pantalla automática**: usa Selenium con Chrome en modo headless (vía `webdriver-manager`, sin configuración manual del driver) para generar una imagen del sitio objetivo.
- 🎨 **Salida en consola a color** con `colorama` para facilitar la lectura de resultados.

## 🛠️ Tecnologías

| Categoría | Herramienta |
|---|---|
| Lenguaje | Python 3.9+ |
| HTTP | `requests`, `urllib3` |
| Automatización de navegador | `selenium`, `webdriver-manager` |
| Salida en consola | `colorama` |
| Resolución DNS / sockets | `socket`, `threading` |
| (Disponibles en el entorno, no usados activamente en el flujo actual) | `httpx`, `dnspython`, `beautifulsoup4`, `Jinja2` |

## 📋 Requisitos previos

- Windows (el script está adaptado específicamente para este entorno)
- Python 3.9 o superior
- Google Chrome instalado (necesario para la captura de pantalla)
- Conexión a internet (para descargar la wordlist de subdominios la primera vez y el ChromeDriver correspondiente)

## 🚀 Instalación

```bash
# 1. Clonar el repositorio
git clone https://github.com/Aldair-Desarrollador-de-Software/BugBounty.git
cd BugBounty

# 2. Instalar las dependencias
pip install requests colorama selenium webdriver-manager httpx dnspython beautifulsoup4 Jinja2 --upgrade
```

## ▶️ Uso

```bash
python bugbounty_toolkit.py
```

El script pedirá el dominio objetivo:

```text
[?] Dominio objetivo (ej: tesla.com): tu-dominio-autorizado.com
```

A partir de ahí, ejecuta automáticamente, en orden:

1. Resolución de IP del dominio
2. Enumeración de subdominios (descarga `common.txt` la primera vez)
3. Escaneo de puertos comunes sobre la IP resuelta
4. Análisis de cabeceras HTTP y detección de WAF
5. Captura de pantalla del sitio (`screenshot_<dominio>.png`)

Al finalizar, muestra un mensaje de escaneo completado y espera que se presione Enter para cerrar.

## ⚙️ Qué hace internamente

| Función | Propósito |
|---|---|
| `descargar_wordlist()` | Descarga una wordlist pública de subdominios (solo la primera vez, se guarda como `common.txt`) |
| `subdominios(domain)` | Prueba hasta 3000 subdominios en paralelo (hilos) resolviendo DNS para cada uno |
| `puertos(ip)` | Intenta conectar por TCP a una lista de puertos comunes y reporta cuáles están abiertos |
| `headers(domain)` | Hace una petición HTTPS y analiza las cabeceras de respuesta, incluyendo detección básica de WAF |
| `screenshot(domain)` | Abre el sitio con Chrome headless vía Selenium y guarda una captura de pantalla |

## 🗺️ Roadmap

- [ ] Parámetros por línea de comandos (`argparse`) en vez de `input()`
- [ ] Exportar resultados a un reporte HTML/JSON (ya están `Jinja2` y `httpx` entre las dependencias)
- [ ] Soporte multiplataforma (actualmente orientado a Windows)
- [ ] Permitir wordlists personalizadas y ajustar el número de hilos
- [ ] Integrar `dnspython` para resolución DNS más robusta (SOA, NS, MX)
- [ ] Detección de tecnologías con `beautifulsoup4` sobre el HTML obtenido

## 🤝 Contribuir

1. Haz un *fork* del proyecto
2. Crea una rama: `git checkout -b feature/nueva-funcionalidad`
3. Realiza tus cambios y *commit*: `git commit -m "feat: agrega nueva funcionalidad"`
4. Sube la rama: `git push origin feature/nueva-funcionalidad`
5. Abre un *Pull Request*

## 📄 Licencia

Distribuido bajo la licencia **MIT**. Consulta el archivo [LICENSE](LICENSE) para más información.

## 👨‍💻 Autor

**Aldair** – Desarrollador de Software

- GitHub: [@Aldair-Desarrollador-de-Software](https://github.com/Aldair-Desarrollador-de-Software)

---

<div align="center">⚠️ Recuerda: usa esta herramienta de forma ética y solo con autorización explícita ⚠️</div>
