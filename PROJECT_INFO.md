# TWS Learning Hub - Project Documentation

## 📍 Location
**Path:** `/root/tws-hub` inside the **infra** LXC container (ID: `200`).

## 🏗️ Architecture
This project is a lightweight, client-side documentation site built with **Docsify**, served via **Nginx**, and exposed to the internet using a **Cloudflare Tunnel**.

- **Frontend:** [Docsify](https://docsify.js.org/) (Renders Markdown on the fly).
- **Web Server:** Nginx (Alpine Linux image).
- **Tunnel:** Cloudflare Tunnel (`cloudflared`) for secure public access without opening ports.

## 📂 Directory Structure

```text
/root/tws-hub/
├── docker-compose.yml   # Defines web and tunnel services
├── index.html           # Main entry point (Config, CSS, Plugins)
├── README.md            # The website's Landing Page content
├── _sidebar.md          # Sidebar navigation menu
├── mock_interview.md    # Mock Interview Q&A page
└── content/
    └── learn.md         # The main TWS documentation content
```

## 🛠️ Maintenance & Operations

### Accessing the Codebase
To make changes, log in to the Proxmox host and enter the `infra` container:
```bash
pct enter 200
cd /root/tws-hub
```

### Updating Content
1.  **Edit Files:** Modify `.md` files (like `content/learn.md` or `mock_interview.md`) directly.
2.  **Immediate Refresh:** Since Docsify renders content client-side, **no build or restart is required** for content changes. Just refresh your browser.

### Updating Configuration (index.html)
If you modify `index.html` (e.g., changing CSS or plugins):
1.  Edit the file.
2.  Refresh your browser (hard refresh `Ctrl+F5` recommended).

### Restarting Services
If the tunnel goes down or you change `docker-compose.yml`:

```bash
# Inside LXC 200 /root/tws-hub
docker compose down
docker compose up -d
```

### Checking Logs / Tunnel URL
To find the public URL or debug errors:

```bash
# Check all logs
docker compose logs -f

# Get just the Tunnel URL
docker compose logs tunnel | grep trycloudflare.com
```

## 📝 Key File Details

- **`index.html`**: Contains the "brain" of the site. It loads the Docsify library, configures the search plugin, copy-code plugin, and contains the custom CSS for the mobile layout and "Download" button.
- **`docker-compose.yml`**: Runs Nginx on port `3004` and connects the `cloudflared` tunnel to it.
