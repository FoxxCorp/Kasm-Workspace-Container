# Kasm Workspace Container: Creality Print

A custom [Kasm Workspaces](https://kasmweb.com) container image pre-configured with **Creality Print**, allowing you to slice 3D models directly in your browser.

---

## 📁 Repository Structure

```text
.
├── Dockerfile-CrealityPrint          # Main Docker build definition
├── src/
│   └── ubuntu/
│       └── install/
│           └── crealityprint/        # Installation scripts, dependencies, and startup configs
└── LICENSE                           # GNU General Public License v3.0
```

---

## 🚀 Getting Started

### Prerequisites
* A running **Kasm Workspaces** installation (or Docker Engine for standalone testing).
* Docker CLI access on your Kasm Agent host (or a private container registry).

### 1. Build the Image

Clone the repository and build the image using `Dockerfile-CrealityPrint`:

```bash
git clone https://github.com
cd Kasm-Workspace-Container
sudo docker build -t crealityprint:local -f Dockerfile-CrealityPrint .
```

### 2. Add to Kasm Workspaces

1. Log into your **Kasm Workspaces** dashboard as an administrator.
2. Navigate to **Workspaces** > **Add Workspace**.
3. Configure the workspace details:
   * **Workspace Type:** `Container`
   * **Friendly Name:** `Creality Print`
   * **Docker Image:** `crealityprint:local` *(or your custom registry tag)*
   * **Docker Registry:** Leave blank if built locally on the Kasm Agent host.
4. Click **Save** and launch the workspace from your user dashboard.

---

## 🛠️ Notes & Configuration

* **AppImage Handling:** Unprivileged containers do not have `/dev/fuse` access by default. The build process extracts the Creality Print AppImage during `docker build` so it runs cleanly without FUSE.
* **Custom Startup:** Check `src/ubuntu/install/crealityprint/` to customize launch behavior, desktop shortcuts, or window sizing.
* **Persistent Storage:** Map a Kasm Persistent Profile or volume mount to `/home/kasm-user` if you want to keep your printer profiles, filament presets, and sliced `.gcode` files across sessions.

---

## 📄 License

This project is licensed under the **GNU General Public License v3.0** — see the [LICENSE](LICENSE) file for details.
