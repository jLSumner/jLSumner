<div align="center">
  <h1>Jayden L. Sumner</h1>
  <p>Systems engineering · Rust infrastructure · Embedded telemetry · Astrophysics</p>
  <p>
    <a href="https://www.jaydensumner.com">Website</a> ·
    <a href="https://doi.org/10.5281/zenodo.23720516">Research (Zenodo)</a>
  </p>
</div>

### Focus areas

- **Systems and infrastructure:** asynchronous backends, terminal command-and-control interfaces, bare-metal OS experiments and multi-node failover pipelines.
- **Hardware and instrumentation:** embedded telemetry clients, custom PWM controllers, 21 cm hydrogen-line receivers (RTL-SDR) and automated telescope hardware.
- **Computational astrophysics:** theoretical cosmology modelling, MCMC pipelines for observational constraints and scalar-field simulations.

### Core stack

| Area | Tools and languages |
| :--- | :--- |
| **Systems and backend** | Rust (`tokio`, `axum`, `sqlx`, `egui`, `ratatui`), C, x86/x86-64 assembly, Linux, Proxmox VE |
| **Mobile** | Kotlin, Jetpack Compose, Firebase Cloud Messaging |
| **Web and data** | Python (`NumPy`, `Matplotlib`), Node.js, JavaScript, PostgreSQL with PostGIS, MySQL |
| **Networking and operations** | Cloudflare Tunnels, Tailscale, Cisco IOS, QEMU, SFTP |
| **Hardware and embedded** | Raspberry Pi (I2C, GPIO), RTL-SDR, analogue and MOSFET PWM, 3D CAD, ABS printing |

### Selected work

- **[Pub?](https://jlsumner.github.io/pub-site/):** a friends-only app for finding locals to grab a drink with. It has an Android app (Kotlin, Jetpack Compose), a Rust API server (Axum, PostgreSQL with PostGIS), live chat and push notifications, drink prices from locals, check-ins and photo verification, and a Rust desktop control panel for moderation, backups and releases.
- **[APOLLO](https://github.com/jLSumner/APOLLO):** a Rust terminal (TUI) command-and-control system with modular infrastructure telemetry.
- **Subtractive Cosmological Model (SCM):** a theoretical cosmology framework, tested against observational data with MCMC and 2D Gross-Pitaevskii simulations.
- **21 cm hydrogen-line receiver:** an RTL-SDR radio astronomy pipeline with custom telemetry and a sheet-metal horn antenna I designed.
- **Encrypted messaging and journal tools:** `COMM`, a cross-platform end-to-end encrypted chat client with a Rust GUI, and an encrypted terminal journal built with `ratatui`.
