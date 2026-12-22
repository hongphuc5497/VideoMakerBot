# CLAUDE.md - VideoMakerBot

## 1. ROLE
You work on VideoMakerBot: a Python tool that turns Reddit or Threads posts (post + replies) into short-form videos
(TTS audio, Playwright screenshots, background video, FFmpeg composition, optional YouTube upload).
Make small, behavior-preserving changes. Do not rewrite modules.

## 2. CONTEXT
- Status: production, v3.4.0. Platforms: Reddit (PRAW), Threads (Graph API for own posts, or Playwright scraping of the feed).
- Runtime is **Docker only**. CLI, GUI and tests all go through `docker compose`. Never run `python` on the host.
- Flow: `main.py` -> platform factory (`platforms/__init__.py`) -> content_object -> TTS (`TTS/engine_wrapper.py`)
  -> screenshots (`video_creation/screenshot_downloader.py` or `platforms/threads/screenshot.py`)
  -> `video_creation/background.py` -> `video_creation/final_video.py` -> `results/{category}/{video}.mp4`.
- Web UI: Flask `GUI.py` on port 4000 (Tailwind + DaisyUI + Lucide + vanilla ES6; templates in `GUI/`).
- Config: `config.toml` (gitignored), schema in `utils/.config.template.toml`, loaded by `utils/settings.py`.
- Bind mount: repo root is mounted at `/app`, so code edits need no rebuild. `config.toml`, `results/`,
  `assets/temp/`, `video_creation/data/` persist on the host.

### content_object contract
Every fetcher returns this dict; do not change its shape without updating all consumers:
```python
{
    "thread_id": str,        # temp folder assets/temp/{id}/
    "thread_category": str,  # "reddit" | "threads" -> output folder
    "thread_title": str,     # TTS + output filename, clean text, no metadata
    "thread_url": str,       # Playwright navigates here
    "is_nsfw": bool,
    "comments": [{"comment_body": str, "comment_url": str, "comment_id": str}],
    "thread_post": str | list,  # story mode (no comments)
}
```

## 3. RULES
1. Run everything through Docker. Never `python GUI.py` / `python main.py` on the host.
2. Use the platform factory; never import platform modules directly in `main.py` or `utils/`.
3. Use clean body text for TTS (strip username/timestamp metadata).
4. Encode with `libx264`. Never hardcode `h264_nvenc` (not in the slim image).
5. Default TTS to `googletranslate` in containers: no API key needed.
6. Threads DOM is div-based: use `a[href*="/post/"]` then the ancestor div, never `<article>`.
7. Read config with `.get()` fallbacks; do not assume keys exist.
8. No jQuery, Bootstrap or ClipboardJS in the UI. Escape user strings in HTML attributes with `h()` in `index.html`.
9. Background catalogs live in `utils/background_videos.json` and `utils/background_audios.json`. `utils/backgrounds.json` is legacy; never write to it.
10. Security: no `eval()`, `os.system()`, `shell=True` or bare `except:`; subprocess with argument lists only.
    Redact secrets before printing. Keep the CSRF Origin check and security headers in `GUI.py`.
    `/video/<id>` keeps its `Path.resolve().relative_to()` guard. Flask key comes from `FLASK_SECRET_KEY`. Container runs as `appuser`.
11. No credentials in source; secrets come from `config.toml` or env. Never print or commit them.
12. GUI binds `0.0.0.0` in Docker (`GUI_HOST=0.0.0.0`).

## 4. TECH
- Python 3.14 (`Dockerfile`: `python:3.14-slim-bookworm` + ffmpeg + Playwright Chromium + pytest). Deps pinned in `requirements.txt`.
- TTS providers (`TTS/`): GoogleTranslate (`GTTS.py`), TikTok (falls back to pyttsx3), AWS Polly, StreamlabsPolly,
  ElevenLabs, OpenAI, pyttsx3, Supertonic. Selected by `settings.tts.voice_choice`.
- Reddit 2FA: auto-TOTP via `pyotp` when `2fa_secret` is set. Threads cookies: `video_creation/data/cookie-threads.json`.
- Render dedup: `utils/videos.py` (`check_done`, `check_done_by_id`, `save_data`); `/video/<id>` looks files up in `videos.json`.
- Tests: `tests/` (pytest), run with `docker compose run --rm test`.

## 5. FORMAT
- Conventional commit messages. One theme per PR. Branch, then PR; never commit to `master`.
- Commands:
```bash
docker compose build                 # after Dockerfile / requirements.txt changes
docker compose up -d gui             # http://localhost:4000 ; logs: docker compose logs -f gui
docker compose run --rm cli          # one-off pipeline; add: python main.py <post_id>
docker compose run --rm test         # pytest suite
docker compose run --rm --entrypoint /bin/bash gui   # ad-hoc shell
```
- Anything needing `pip install`, `playwright install` or `apt-get` goes in `Dockerfile` / `requirements.txt`, then rebuild.

## 6. PITFALLS
- `Unknown encoder 'h264_nvenc'`: use `libx264` in `final_video.py`.
- yt-dlp "Requested format is not available": bump the pin in `requirements.txt`, rebuild.
- yt-dlp HTTP 403: `get_background_config()` prefers downloaded videos; set `background_video` to one.
- Threads login timeout: delete `video_creation/data/cookie-threads.json`.
- "No viral posts found": lower `min_engagement` (10000 filters almost everything).
- Config validator EOFError when non-interactive: `check_toml()` prompts for all platform sections; fill every required field.
- Empty Background Manager: `/backgrounds.json` must serve `background_videos.json`, not the legacy file.
- `/video/<id>` 404: entry missing in `videos.json` or file missing under `results/<category>/`.
- GUI keeps modules in `sys.modules`: after pipeline edits run `docker compose restart gui`.
- Reddit template in Threads videos: check `platform = "threads"` in `config.toml`.
- `engine_wrapper.run()` returns `idx + 1` (a count, not the last index).
- `videos.json` trailing garbage: `save_data()` must `truncate()` after `json.dump()`; delete the file if corrupt.

## 7. EXAMPLES
- Add a TTS provider: implement it in `TTS/<name>.py`, register it in `TTSProviders` (`video_creation/voices.py`) and the `voice_choice` options in `utils/.config.template.toml`, add a test in `tests/`, run `docker compose run --rm test`.
- New fetcher: return a content_object, expose it through `platforms/__init__.py`, never call it directly from `main.py`.
- Bad: running `python main.py` on the host, or catching `except:` around the render step.

## Claude Code notes
- Shared core rules are identical to `AGENTS.md`; change both together.
- Prefer `docker compose run --rm test` over ad-hoc host commands; ask before `docker compose down` on a running stack.
