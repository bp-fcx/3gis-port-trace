# 3-GIS Port Trace V4

Deploy index.html at the root of the existing GitHub Pages repository. Configure 3-GIS CORS to permit the exact Pages origin (scheme and hostname, no path), GET and OPTIONS, and Authorization or the actual custom token header. Preflight must be accepted without requiring a token.

Enter the 3-GIS API token at runtime, choose its documented authentication format, and run a trace using a Fiberport threegisid. Bearer is the initial test mode, not a verified requirement. Token modes omit cookies. Optional ArcGIS OAuth is only for numeric port lookup. Do not commit tokens or trace data. Use corporate-approved hosting; private repository does not necessarily mean private Pages.

Live API and trace schema are unverified. The diagram is provisional and map uses returned supported geometry only.
