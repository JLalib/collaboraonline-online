# 📦 Collabora Online: Repositorio de Seguimiento y Artefactos de Despliegue

[![GitHub Repo](https://img.shields.io/badge/GitHub-CollaboraOnline%2Fonline-blue?logo=github)](https://github.com/CollaboraOnline/online)
[![Docker Image](https://img.shields.io/badge/Docker-ghcr.io%2Fcollaboraonline%2Fonline-blue?logo=docker)](https://github.com/CollaboraOnline/online/pkgs/container/online)
[![License](https://img.shields.io/badge/License-MPL%202.0-orange)](https://www.mozilla.org/en-US/MPL/2.0/)

---

## 📋 Descripción general

**Collabora Online** es una suite ofimática colaborativa basada en **LibreOffice Technology** que permite editar documentos, hojas de cálculo y presentaciones directamente en el navegador. Este repositorio GitHub (**CollaboraOnline/online**) **no contiene el código fuente principal** —este se desarrolla en [Gerrit](https://gerrit.collaboraoffice.com/)—, sino que actúa como:

- Rastreador de incidencias y solicitudes de características (**GitHub Issues**)
- Punto de publicación de **imágenes de contenedor nocturnas** (nightly builds)
- Publicación del **chart Helm** para Kubernetes (`kubernetes/helm/`)
- Espejo de solo lectura con instrucciones de compilación en [`CollaboraOnline/online.mirror`](https://github.com/CollaboraOnline/online.mirror)

> **Nota:** Los *pull requests* solo se aceptan para las partes que este repositorio posee: el chart Helm (`kubernetes/helm/`) y la construcción de la imagen Docker (`docker/from-source-gh-action/`).

---

## ✨ Características principales

- 🐛 **Seguimiento de incidencias y solicitudes de características** — GitHub Issues es el canal oficial para reportar bugs y pedir nuevas funcionalidades.
- 🌙 **Imágenes de contenedor nocturnas** — Se publican automáticamente desde este repositorio para probar los últimos cambios.
- ☸️ **Chart Helm para Kubernetes** — Incluido en `kubernetes/helm/` para despliegues en clústeres.
- 📖 **Espejo de código fuente de solo lectura** — Disponible en `CollaboraOnline/online.mirror` con instrucciones de compilación y documentación del proyecto.
- 💬 **Comunidad y soporte** — Canales en Matrix (`#cool-dev`), Telegram, foro Discourse y traducciones en Weblate.

---

## 📋 Requisitos del sistema

- 🐳 **Docker** para ejecutar la imagen nocturna publicada
- ☸️ **Kubernetes y Helm** si se utiliza el chart oficial
- 🔐 **Acceso a Gerrit** ([https://gerrit.collaboraoffice.com/](https://gerrit.collaboraoffice.com/)) para contribuir al código fuente

---

## 🐳 Instalación

### Con Docker Compose (imagen nocturna)

La imagen se publica desde este repositorio; consulte la [página de paquetes de GitHub](https://github.com/CollaboraOnline/online/pkgs/container/online) para la etiqueta más reciente.

```bash
docker pull ghcr.io/collaboraonline/online:nightly
```

```yaml
# docker-compose.yml (ejemplo genérico; ajuste puertos y variables según la documentación oficial)
version: '3.8'

services:
  collabora:
    image: ghcr.io/collaboraonline/online:nightly
    container_name: collabora
    ports:
      - "9980:9980"
    restart: unless-stopped
    # Añada variables de entorno, volúmenes y configuración según necesidades
```

### Desplegar con Helm en Kubernetes

El chart Helm reside en `kubernetes/helm/` dentro del repositorio.

```bash
helm repo add collabora https://collaboraonline.github.io/online/
helm install mi-collabora collabora/online --namespace collabora --create-namespace
```

---

## ⚙️ Configuración

1. **Variables de entorno** — Configure según la documentación oficial (dominios WOPI, certificados SSL, límites de memoria, etc.).
2. **Puertos** — Por defecto el contenedor expone el puerto **9980**; mapee según su reverse proxy.
3. **Almacenamiento persistente** — Monte volúmenes para datos de configuración y caché si procede.
4. **Integración WOPI** — Configure el *host* WOPI (Nextcloud, ownCloud, Seafile, etc.) para permitir la edición de documentos.
5. **Certificados TLS** — Para producción, termine TLS en un reverse proxy (Traefik, Nginx, Caddy) y pase tráfico plano al contenedor.

---

## 🚀 Primeros pasos

1. **Obtenga la imagen nocturna**  
   `docker pull ghcr.io/collaboraonline/online:nightly`
2. **Ejecute el contenedor** (ajuste puertos y variables)  
   `docker run -d --name collabora -p 9980:9980 ghcr.io/collaboraonline/online:nightly`
3. **Verifique el servicio** — Acceda a `http://<host>:9980` (o la URL de su reverse proxy).
4. **Integre con su backend WOPI** — Configure Nextcloud, ownCloud, Seafile u otro almacenamiento compatible.
5. **Pruebe la edición colaborativa** — Abra un documento ODF/OOXML/PDF y colabore en tiempo real.

---

## 💡 Casos de uso

- ✍️ **Edición colaborativa en tiempo real** de documentos ODF, OOXML y PDF en el navegador.
- 🔗 **Integración en plataformas** de sincronización y compartir archivos (Nextcloud, ownCloud, Seafile, etc.).
- 🏢 **Despliegue on-premise** para soberanía de datos y cumplimiento normativo.
- 🎓 **Entornos educativos y empresariales** que requieren suite ofimática completa sin cliente de escritorio.

---

## 🔒 Acceso remoto seguro

Para exponer Collabora Online de forma segura:

- Use un **reverse proxy** (Traefik, Nginx, Caddy) con **TLS válido** (Let's Encrypt o certificado propio).
- Restrinja el acceso mediante **autenticación** (OAuth, LDAP, Basic Auth) a nivel de proxy.
- Configure **`aliasgroup`** y **`wopi_allow_list`** para limitar orígenes WOPI permitidos.
- Considere **VPN / Tailscale / Cloudflare Tunnel** para acceso sin puertos abiertos en Internet.

---

## 🛠️ Gestión y mantenimiento

### Actualizar imagen nocturna

```bash
docker pull ghcr.io/collaboraonline/online:nightly
docker stop collabora
docker rm collabora
docker run -d --name collabora -p 9980:9980 ghcr.io/collaboraonline/online:nightly
```

### Actualizar despliegue Helm

```bash
helm repo update
helm upgrade mi-collabora collabora/online --namespace collabora
```

### Compilar desde el espejo de solo lectura

```bash
git clone https://github.com/CollaboraOnline/online.mirror.git
cd online.mirror
# Seguir las instrucciones de README.md para dependencias y build
```

### Contribuir al código fuente (Gerrit)

```bash
# Configurar git-review para Gerrit
git clone https://gerrit.collaboraoffice.com/online
cd online
# Desarrollar, commit y enviar revisión
git push origin HEAD:refs/for/main
```

---

## 📝 Licencia

Este proyecto se publica bajo la **Mozilla Public License 2.0 (MPL-2.0)**.  
Consulte el archivo `LICENSE` en el repositorio para detalles completos.

---

> 📖 **Artículo original:** [Collabora Online: repositorio de seguimiento y artefactos de despliegue](https://genbyte.blogspot.com/2026/11/collabora-online-repositorio-de.html)  
> 🎥 **Vídeo tutorial:** [Canal GENBYTE en YouTube](https://www.youtube.com/@GENBYTE)