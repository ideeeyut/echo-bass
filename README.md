# Echo Bass

A phone-friendly ear-training game for bass. It plays a note or an interval, and you match it on your bass. The phone's mic listens, and the game tells you if you got it right.

- **Single notes**: match a note anywhere in your chosen fret range.
- **Intervals**: play the root, then the interval. If you miss, it names the interval you actually played.
- 4- or 5-string, adjustable fret range, interval selection, up/down/both, melodic or harmonic prompts.
- Live tuner and fretboard; score, streak and first-try accuracy are saved in the browser.

## Running it

It's one static file, `index.html`. Browsers only allow mic access over **HTTPS** (or `localhost`), so serve it from somewhere with TLS:

```
docker run -d --name echo-bass --restart unless-stopped \
  -v "$PWD":/usr/share/nginx/html:ro -p 8088:80 nginx:alpine
```

Put that behind a reverse proxy with a certificate, or use GitHub Pages. Open it in Safari or Chrome, tap Start, and allow the microphone. Earbuds work best.
