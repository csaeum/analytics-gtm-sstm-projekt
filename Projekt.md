<!-- Projekt.md - GTM-SSTM - START -->
# Docker Stack: Google Tag Manager – Server-Side Tagging (SSTM)

Selbst gehostetes Google Tag Manager Server-Side-Tagging. Zwei Container aus demselben
Google-Image:

- **Tag-Server** (`gtm-tag-server`): produktiver Endpunkt
- **Preview-Server** (`gtm-preview-server`): Debugging & Vorschau

Routing/TLS via Traefik (`traefik_proxy_network`), Self-Healing via Autoheal
(beide Container tragen `autoheal=true` + Healthcheck auf `/healthy`).

## Image
<https://gcr.io/cloud-tagging-10302018/gtm-cloud-image>

## Doku (Google)
<https://developers.google.com/tag-platform/tag-manager/server-side>
<!-- Projekt.md - GTM-SSTM - ENDE -->
