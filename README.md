# 🎵 Music Downloader for DJs

Una herramienta personal para descargar música desde **Spotify, YouTube y SoundCloud** en formato MP3/WAV optimizado para DJs.

## 🎯 ¿Qué resuelve?

```
❌ Problema: Tienes que ir a Spotify, YouTube y SoundCloud por separado
✅ Solución: Pega URL + click → descargado en calidad DJ
```

**Características:**
- 🎶 Descarga desde Spotify, YouTube, SoundCloud
- 📊 Selección de bitrate (128, 192, 320 kbps)
- 💾 Descarga local automática
- ☁️ Sincronización opcional a Google Drive
- ⚡ Interfaz simple y rápida (< 30 segundos por canción)
- 📱 Responsive (desktop + mobile web)

---

## 🚀 QUICK START

### **Requisitos Previos**
- Node.js 20+ LTS
- npm o yarn
- FFmpeg instalado (`brew install ffmpeg` en Mac / `apt install ffmpeg` en Linux)
- Python 3.8+ (para yt-dlp y spotdl)

### **Instalación (2 minutos)**

```bash
# Clonar repo
git clone https://github.com/tu-usuario/music-downloader.git
cd music-downloader

# Instalar dependencias (backend)
npm install

# Instalar dependencias (frontend)
cd public
npm install
cd ..

# Configurar variables de entorno
cp .env.example .env
# Edita .env con tus credenciales Google Drive (si quieres cloud sync)

# Iniciar en desarrollo
npm run dev
```

La app estará disponible en: `http://localhost:5173` (frontend)
API backend: `http://localhost:3000`

---

## 📁 ESTRUCTURA DEL PROYECTO

```
music-downloader/
├── src/                          # Backend (Node.js + Express)
│   ├── presentation/             # Controllers, Routes
│   ├── application/              # Use Cases, Services
│   ├── domain/                   # Entities, Interfaces
│   ├── infrastructure/           # Drivers (yt-dlp, FFmpeg, GDrive)
│   └── index.ts
│
├── public/                       # Frontend (React + Vite)
│   ├── src/
│   │   ├── components/           # React components
│   │   ├── pages/                # Páginas principales
│   │   ├── hooks/                # Custom hooks
│   │   ├── api/                  # Llamadas HTTP
│   │   └── store/                # Estado global (Zustand)
│   └── vite.config.ts
│
├── tests/                        # Pruebas unitarias e integración
├── docker/                       # Dockerfile para producción
├── package.json
├── tsconfig.json
└── README.md (este archivo)
```

---

## 🏗️ ARQUITECTURA

### **Stack Tecnológico**

| Capa | Tecnología | Razón |
|------|-----------|-------|
| **Frontend** | React 18 + TypeScript | Experiencia previa |
| **Backend** | Node.js + Express | Rápido, ligereza |
| **Audio Download** | yt-dlp, spotdl, scloudl | Best-in-class |
| **Conversión** | FFmpeg | Estándar industria |
| **Base Datos** | SQLite (local) | Cero config |
| **Cloud** | Google Drive API | Gratis, fácil auth |
| **Deploy** | Vercel / Railway | Serverless, simple |

### **Flujo de Datos (Happy Path)**

```
Usuario pega URL
         ↓
  Valida frontend
         ↓
  POST /api/download
         ↓
  Backend detecta plataforma
         ↓
  yt-dlp / spotdl descarga stream
         ↓
  FFmpeg convierte a MP3/WAV
         ↓
  Guarda en /downloads/ local
         ↓
  Opcional: Sube a Google Drive
         ↓
  Responde al usuario ✅
```

### **Patrón de Arquitectura: Clean Architecture**

Dividimos la app en **4 capas independientes:**

```
Presentation (UI/Routes)
     ↓
Application (Lógica de negocio)
     ↓
Domain (Entidades, reglas)
     ↓
Infrastructure (Librerías externas)
```

**Beneficio:** Cambiar de Vercel a Railway, o de SQLite a PostgreSQL, sin reescribir todo.

Para más detalles → ver `architecture.md`

---

## 📖 GUÍA DE DESARROLLO

### **Comandos Principales**

```bash
# Desarrollo (hot reload)
npm run dev

# Build para producción
npm run build

# Ejecutar tests
npm run test

# Linter (verificar código)
npm run lint

# Linter + fix automático
npm run lint:fix

# Ver logs de la app
npm run logs
```

### **Añadir nueva plataforma (ej: TikTok)**

1. **Crear driver:**
```typescript
// src/infrastructure/downloaders/TikTokDownloader.ts
class TikTokDownloader implements IDownloader {
  async download(url: string): Promise<string> {
    // Integrar TikTok downloader library
    return filePath;
  }
}
```

2. **Registrar en factory:**
```typescript
// src/infrastructure/downloaders/DownloaderFactory.ts
if (url.includes('tiktok.com')) {
  return new TikTokDownloader();
}
```

3. **¡Listo!** La app funciona sin cambios más.

---

## 🔐 SEGURIDAD

### **Validaciones**

- ✅ Validación de URL (frontend + backend)
- ✅ Rate limiting (máx 5 descargas/minuto)
- ✅ Timeout de descarga (máx 5 minutos)
- ✅ Autenticación Google Drive via OAuth2

### **Privacidad**

- 🔒 Descargas locales (no suben a servidor externo)
- 🔒 Google Drive auth segura (never store password)
- 🔒 No rastreo de usuario
- 🔒 Puedes usar offline (excepto Google Drive sync)

---

## 🚀 DEPLOYMENT

### **Opción 1: Vercel (Recomendada - Gratis)**

```bash
# Instalar Vercel CLI
npm i -g vercel

# Deploy
vercel
```

### **Opción 2: Railway**

```bash
# Login
railway login

# Deploy
railway up
```

### **Opción 3: Docker (VPS)**

```bash
# Build image
docker build -f docker/Dockerfile -t music-downloader .

# Run
docker run -p 3000:3000 \
  -e GOOGLE_DRIVE_CLIENT_ID=xxx \
  -e GOOGLE_DRIVE_CLIENT_SECRET=xxx \
  music-downloader
```

---

## 🐛 TROUBLESHOOTING

### **"FFmpeg no encontrado"**
```bash
# Mac
brew install ffmpeg

# Linux
sudo apt install ffmpeg

# Windows
# Descargar de https://ffmpeg.org/download.html
# Añadir a PATH
```

### **"yt-dlp error: Video not available"**
- La canción puede no estar disponible en tu país
- Intenta con otra URL de la misma canción

### **"Google Drive auth failed"**
- Verifica que tu `GOOGLE_DRIVE_CLIENT_ID` en `.env` sea correcto
- Genera nuevas credenciales en Google Cloud Console

### **La descarga tarda > 30 segundos**
- Vercel tiene límite de 60s. Para descargas más largas:
  - Implementar job queue (Bull + Redis)
  - O usar Railway (sin límite de timeout)

---

## 📊 ESTRUCTURA DE DATOS

### **Tabla de Descargas**

```sql
downloads (
  id: UUID,              -- Identificador único
  url: string,           -- URL original
  platform: enum,        -- 'spotify' | 'youtube' | 'soundcloud'
  title: string,         -- Título de la canción
  artist: string,        -- Artista
  bitrate: number,       -- 128 | 192 | 320
  format: enum,          -- 'mp3' | 'wav'
  file_path: string,     -- Ruta local al archivo
  status: enum,          -- 'pending' | 'downloading' | 'done' | 'error'
  downloaded_at: timestamp,
  file_size_mb: float
)
```

---

## 🧪 TESTING

### **Unit Tests** (Lógica pura)
```bash
npm run test:unit
```

### **Integration Tests** (Flujo completo)
```bash
npm run test:integration
```

### **Coverage**
```bash
npm run test:coverage
```

---

## 🔄 CI/CD

Cada push a `main` ejecuta automáticamente:
- ✅ Tests unitarios
- ✅ Linter
- ✅ Build
- ✅ Deploy a Vercel

Ver `.github/workflows/ci-cd.yml` para detalles.

---

## 📈 ROADMAP

### **Fase 1: MVP (ACTUAL)**
- [x] Descarga desde Spotify/YouTube/SoundCloud
- [x] Conversión a MP3/WAV
- [x] Selección de bitrate
- [x] Web UI simple
- [ ] Google Drive sync (post-MVP)

### **Fase 2: Mejoras**
- [ ] React Native para iOS/Android
- [ ] Historial de descargas
- [ ] Playlist management
- [ ] Búsqueda integrada

### **Fase 3: Escalabilidad**
- [ ] Base de datos PostgreSQL
- [ ] Job queue para descargas async
- [ ] Analytics básicas
- [ ] Versión pública (si lo deseas)

---

## 💡 TIPS PARA DESARROLLO

1. **Comienza con Postman:** Testa la API antes de tocar frontend
2. **Database mock:** Durante desarrollo, usa en-memory DB
3. **Environment variables:** Siempre usa `.env`, nunca hardcodees secrets
4. **Tests primero:** Escribe test → código → test pasa (TDD)
5. **Commit pequeños:** Un cambio por commit, fácil de revertir

---

## 📞 SOPORTE

¿Problemas?
- 📖 Chequea `docs/` folder
- 🐛 Abre issue en GitHub
- 💬 Pregunta en Discord (si tienes comunidad)

---

## 📄 LICENCIA

MIT License - Usa libremente, incluir créditos.

---

## 🙏 CRÉDITOS

- **yt-dlp** - YouTube downloader
- **spotdl** - Spotify downloader
- **FFmpeg** - Audio conversion
- **React** - Frontend
- **Express** - Backend

---

**Hecho con ❤️ para DJs**

```
Happy downloading! 🎵
```
