# APE: Nginx Proxy Inverso & Load Balancer Cluster

Arquitectura de alta disponibilidad desplegada mediante Docker Compose, diseñada para entornos tácticos de alto rendimiento con balanceo de carga y optimización de activos mediante caché.

## 🖼️ Visual Preview

### Interface Dashboard
![APE Dashboard](www/assets/screenshots/dashboard.png)

### Auditoría de Balanceo (Verificación de Nodos)
Para garantizar la transparencia, el sistema firma cada respuesta con la identidad del servidor que la procesó:

| Nodo Apache 1 | Nodo Apache 2 |
| :---: | :---: |
| ![Node 1](www/assets/screenshots/audit_node_1.png) | ![Node 2](www/assets/screenshots/audit_node_2.png) |

## 🚀 Características del Sistema

- **Balanceador de Carga (Nginx)**: Distribuye el tráfico de forma equitativa entre dos nodos Apache.
- **Proxy Inverso**: Oculta la infraestructura interna y centraliza las comunicaciones.
- **Caché Avanzado**: 
    - Caché general de **10 minutos**.
    - Caché de activos estáticos (imágenes, vídeos, CSS, JS) de **1 hora**.
    - Límite de espacio en disco de **1GB**.
- **Infraestructura Dual**: Dos instancias de Apache sirviendo el mismo contenido sincronizado.
- **Diseño Premium**: Web "APE" integrada con Glassmorphism y visuales de alta calidad.

## ⚙️ Especificaciones Técnicas

- **Puerto de Acceso**: `9000`
- **Imágenes Docker**: 
    - Nginx: `nginx:alpine` (Oficial de Docker Hub)
    - Apache: `httpd:alpine` (Oficial de Docker Hub)
- **Volumen Compartido**: `./www` (Sincronización en tiempo real desde el host).

## 🛠️ Cómo Iniciar

1. Asegúrate de tener **Docker Desktop** instalado y ejecutándose.
2. Navega a la carpeta del proyecto en tu terminal.
3. Ejecuta el comando de orquestación:
   ```powershell
   docker-compose up -d
   ```
4. Accede a la interfaz en tu navegador:
   > [http://localhost:9000](http://localhost:9000)

## 📂 Estructura del Repositorio

- `docker-compose.yml`: Orquestación de servicios y redes.
- `nginx/nginx.conf`: Configuración balanceada y comentada.
- `www/`: Carpeta compartida con la web (HTML, CSS, Assets).
- `.gitignore`: Filtros de archivos tácticos.

---
**APE Network: Infrastructure Managed. Ready for deployment.**
