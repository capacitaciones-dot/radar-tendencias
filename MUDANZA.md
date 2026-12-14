# Mudanza de la plataforma a otra cuenta de GitHub

Esta rama (`exportar`) es una copia limpia de la plataforma: todo el código, la configuración, los planes, el banco de
historias, el radar y la página, **sin** los videos ya producidos (3 GB) ni su historial. La página y los botones se
ajustan solos a la cuenta nueva (leen el dueño y el nombre del repositorio de la dirección de GitHub Pages).

## 1. Crear la copia (Claude Code en el computador, con Git y GitHub CLI instalados y sesión iniciada en la cuenta nueva)

```
git clone --branch exportar --single-branch https://github.com/gmorenocoach/radar-tendencias.git radar-tendencias
cd radar-tendencias
git checkout -b main
gh repo create radar-tendencias --public --source . --remote nuevo --push
```

Público hace falta para GitHub Pages gratis; no contiene claves. (Privado + Pages exige un plan de pago.)

## 2. Secretos (Settings → Secrets and variables → Actions → New repository secret)

| Secreto | Para qué | ¿Obligatorio? |
|---|---|---|
| `YOUTUBE_API_KEY` | Radar, oportunidades, competencia, auditoría | Sí (Google Cloud → YouTube Data API v3 → clave de API) |
| `ANTHROPIC_API_KEY` | Guiones, ADN, planes, historias | Sí para producir (console.anthropic.com → API keys; poner límite de gasto) |
| `ELEVENLABS_API_KEY` | Voz de los Shorts de Equilíbrate / Soy Integral | Sí para producir |
| `PIXABAY_API_KEY` | Metraje de archivo (modo b-roll) | Recomendado (gratis) |
| `FAL_KEY` | Imágenes de Germancho (modo ilustración) | Solo si se sigue usando Germancho |
| `PEXELS_API_KEY` | Metraje alternativo | Opcional |

## 3. Activar

1. Settings → Pages → Source: «Deploy from a branch» → `main` / raíz → Save. La página queda en
   `https://<cuenta>.github.io/radar-tendencias/`.
2. Settings → Actions → General → Workflow permissions: «Read and write permissions» → Save.
3. Actions → habilitar los workflows (GitHub los deja apagados en las copias) → «Radar de tendencias» → Run workflow.
4. Token para los botones de la página: github.com/settings/personal-access-tokens → nuevo token de grano fino solo para
   este repositorio con **Actions: lectura y escritura** (en español puede aparecer como «Comportamiento») y
   **Contenido: lectura y escritura** → pegarlo en la página, pestaña Plan → «configurar token».
5. Para que Claude trabaje sobre el repositorio desde claude.ai: instalar la app de Claude en la cuenta nueva
   (github.com/apps/claude) con acceso a `radar-tendencias`.

## 4. Lo que no se muda solo

- Los videos ya producidos siguen en `gmorenocoach/radar-tendencias` (se pueden descargar desde su página).
- Los canales de YouTube, ElevenLabs, Anthropic y la plataforma EQUILÍBRATE son cuentas aparte: esta copia solo usa las
  claves que se le pongan.
