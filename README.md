# MissionLab

Один комплект файлов для GitHub Pages:

| Файл | Назначение |
|------|------------|
| `index.html` | Приложение (HTML + CSS + JS) |
| `mat.jpg` | Поле BIOGLOW |
| `mpy-cross.wasm` | Компилятор Pybricks (WebAssembly) |

## Как залить на GitHub

1. Создай репозиторий (или открой `missionlabfll.github.io`).
2. Залей **все три файла** в корень (или в одну папку).
3. Включи **GitHub Pages** (Settings → Pages → Deploy from branch `main` / root).
4. Открой сайт: `https://<user>.github.io/` или `https://<user>.github.io/<repo>/`.

Важно: на Pages нужен именно `index.html`, не `MissionLab.html`.

## Локально

```bash
# из папки с файлами
python3 -m http.server 8080
```

Открой http://localhost:8080 — через `file://` WASM может не загрузиться (ограничение браузера).
