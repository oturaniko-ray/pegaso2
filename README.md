# PEGASO AI

Asistente personal local 100% offline. Escucha, comprende, habla, ejecuta comandos del SO, recuerda preferencias, predice necesidades y se adapta con el tiempo. Todo mediante un HUD futurista estilo centro de mando militar.

## Principios rectores

- **100% local y privado**: nada sale del equipo. Sin telemetría, sin nube.
- **Stack desacoplado**: backend Python (orquestador) + frontend React (HUD cliente estático).
- **Tipado estricto y validación** en todos los límites del sistema.
- **Metodología multiagente**: Arquitecto -> Desarrollador -> Auditor -> Corrector en cada fase.

## Arquitectura

```
pegaso_final/
├── backend/     # Python + FastAPI (orquestador central)
│   ├── api/     # Routers HTTP + WebSocket
│   ├── audio/   # STT (faster-whisper), TTS (Piper), VAD (Silero), Wake word
│   ├── llm/     # Cliente Ollama (llama3.2:3b por defecto)
│   ├── memory/  # SQLite + Alembic migraciones
│   ├── so_control/  # psutil, pyautogui, subprocess, nmap
│   ├── face/    # InsightFace
│   ├── messaging/   # Telegram (python-telegram-bot) + WhatsApp (puente Baileys)
│   └── agents/  # 4 agentes: arquitecto, desarrollador, auditor, corrector
├── frontend/    # React 19 + Vite + Three.js + Tailwind 4 (HUD)
│   └── src/
│       ├── components/  # Orb3D, Sidebar, Topbar, paneles HUD
│       ├── stores/      # Zustand (WebSocket + REST state)
│       └── hooks/       # usePegasoVoice, useHardware, etc.
├── docs/        # Especificacion maestra, ADRs, contratos, esquema BD
├── scripts/     # dev.sh, start.sh, stop.sh, status.sh
└── pyproject.toml + package.json
```

## Stack definitivo

| Capa | Tecnologia |
|---|---|
| Backend | Python 3.12 + FastAPI + uvicorn |
| LLM | Ollama local (modelo default `llama3.2:3b`) |
| STT | faster-whisper (Whisper local) |
| TTS | Piper (`es_MX-claude-high.onnx`) |
| VAD | silero-vad |
| Wake word | OpenWakeWord / Porcupine |
| Facial | InsightFace + opencv |
| SO | psutil, pyautogui, subprocess, nmap |
| Memoria | SQLite + SQLAlchemy/SQLModel + Alembic |
| Frontend | React 19 + Vite + TypeScript + Tailwind 4 |
| 3D HUD | three.js + @react-three/fiber + @react-three/drei |
| Estado | Zustand |
| Validacion | Zod (frontend) + Pydantic v2 (backend) |
| Mensajeria | python-telegram-bot (Telegram) + Baileys puente Node (WhatsApp) |

## Requisitos previos

1. Python 3.12+ (`python3 --version`)
2. Node 24+ (`node --version`)
3. Ollama corriendo con el modelo default:
   ```bash
   ollama serve
   ollama pull llama3.2:3b
   ```
4. `uv` instalado (`curl -LsSf https://astral.sh/uv/install.sh | sh`)
5. Sistema audio: `pyaudio` requiere `portaudio19-dev` (`sudo apt install portaudio19-dev`)

## Como levantar (modo desarrollo)

```bash
./scripts/dev.sh
```

Esto arranca en paralelo:
- Backend FastAPI en `http://localhost:8000`
- Frontend Vite en `http://localhost:5173`

## Estado del proyecto

Fase 0 completada - Fundacion del repo.
Ver `docs/BITACORA.md` y `docs/ESPECIFICACION_MAESTRA.md` para el plan completo.

## Documentacion clave

- `docs/ESPECIFICACION_MAESTRA.md` - Vision, modulos, reglas de oro.
- `docs/ARQUITECTURA.md` - ADRs maestros.
- `docs/CONTRATOS_CAPAS.md` - Contratos REST/WS.
- `docs/ESQUEMA_BD.md` - Schema SQLite.
- `docs/UI_UX_HUD.md` - Diseno del HUD.

## Licencia

Privado - uso personal.
