# Sitio web MiAcademia — GitHub Pages

Publicado en: **https://henrycobos.github.io/academia-pro/**

## URLs para App Store Connect

| Campo en App Store Connect | URL |
|----------------------------|-----|
| **Privacy Policy URL** | https://henrycobos.github.io/academia-pro/privacidad.html |
| **Support URL** | https://henrycobos.github.io/academia-pro/soporte.html |
| **Marketing URL** | https://henrycobos.github.io/academia-pro/ |

## Archivos

| Archivo | Descripción |
|---------|-------------|
| `index.html` | Página de marketing |
| `privacidad.html` | Política de privacidad |
| `soporte.html` | Centro de ayuda |
| `terminos.html` | Términos de uso y suscripción |
| `styles.css` | Estilos compartidos |

## Contacto de soporte

**Apper2025@icloud.com**

## Despliegue automático

Cada push a `main` que modifique `website/` activa el workflow
`.github/workflows/deploy-pages.yml` y publica en GitHub Pages.

Para forzar un despliegue manual: GitHub → Actions → Deploy GitHub Pages → Run workflow.

## Primera vez (si Pages no está activo)

1. Ve a **Settings → Pages** en el repo `HenryCobos/academia-pro`
2. En **Build and deployment → Source**, selecciona **GitHub Actions**
3. Espera 1–2 minutos tras el primer push

## Constantes en la app

Las mismas URLs están en `src/constants/legal.ts` y se usan en Configuración y Paywall.
