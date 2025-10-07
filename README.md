Local testing and video setup

This project contains a hero background video. Browsers generally won't load absolute filesystem paths (like `D:\...`) from an HTML page, and serving files over `file://` may produce inconsistent behavior. Follow the steps below to test the video locally.

1) Ensure the video file is in the site's `Videos` folder

- Create a `Videos` folder under the project root if it doesn't exist:

```powershell
# from the project root (GhostApparelSite)
New-Item -ItemType Directory -Path .\Videos -Force
```

- Move or copy your video into that folder (example):

```powershell
# adjust the source path if necessary
Move-Item -Path "D:\Code2\Videos\your-temp-video.mp4" -Destination .\Videos\your-temp-video.mp4
# or copy instead:
# Copy-Item -Path "D:\Code2\Videos\your-temp-video.mp4" -Destination .\Videos\your-temp-video.mp4
```

2) (Optional) Add a small poster image for the video, named `poster.jpg`, in `Videos/` to show before the video loads.

3) Serve the site over HTTP (recommended)

- If you have Python 3 installed, run this from the site folder (`GhostApparelSite`):

```powershell
# run from d:\Code2\GhostApparelSite
python -m http.server 8000
```

- Open your browser and visit: http://localhost:8000/

4) Debug tips

- If the video doesn't autoplay, try clicking play using the controls. Some browsers prevent autoplay unless muted (the page already sets muted).
- Open DevTools (F12) → Network tab and refresh. Look for the video request and any error codes (404, 403, etc.).
- If the video request shows 404, confirm the file name and path exactly (case-insensitive on Windows but still ensure spelling).
- If you see MIME type issues, serving via a simple HTTP server like Python's http.server will usually set correct headers.

If you want, I can:
- Move the `your-temp-video.mp4` file into `GhostApparelSite/Videos` for you (I can copy it if you prefer) and create a poster.jpg placeholder.
- Or I can revert changes if you'd rather keep the absolute path (not recommended).

Tell me which of these you'd like me to do next.