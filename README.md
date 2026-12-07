# latlong-viewer

Full-screen viewer for equirectangular (lat-long) 360° stills and video, built for iPhone Safari.

Live: https://aronhjarta.github.io/latlong-viewer/

- Per-pixel ray lookup (no sphere mesh), seam-safe gradients, mipmaps + 16× anisotropic, linear-light filtering
- Renders at full device pixel ratio; readout compares source vs screen px/°
- Motion (IMU) look-around with drag offset for yaw; pinch to zoom
- Files are read locally on the device; nothing is uploaded
