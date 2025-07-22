# MMM-Chores Wiki

This page collects tips and instructions for running the **MMM-Chores** module and its admin portal. Use it as a troubleshooting reference for common issues such as reading logs, locating the admin UI and resolving port or network problems.

---

## 📚 Table of Contents

- [Reading Logs](#reading-logs)
- [Accessing the Admin Portal](#accessing-the-admin-portal)
- [Changing the Admin Port](#changing-the-admin-port)
- [Resolving Port Issues](#resolving-port-issues)
- [Finding the MagicMirror IP Address](#finding-the-magicmirror-ip-address)
- [MMM-Chores Docker Usage Guide](#mmm-chores-docker-usage-guide)
- [Recommended Docker Run Command](#recommended-docker-run-command)
- [Docker Compose Example](#docker-compose-example)
- [Determining the Admin Portal IP](#determining-the-admin-portal-ip)
- [Resolving IP Issues](#resolving-ip-issues)
- [Related Files and Paths](#related-files-and-paths)
- [Troubleshooting Checklist](#troubleshooting-checklist)

---

## ✅ Troubleshooting Checklist

- [ ] Confirm that **MagicMirror is running** (use `pm2 status` or check the terminal if running manually).

- [ ] Confirm that npm is updated to latest version

- [ ] Confirm that Magicmirror is updated to latest version

- [ ] Confirm that the **MMM-Chores module is present in `config/config.js`** and correctly configured.
- [ ] Confirm that the **`adminPort` in `config.js` matches the port you're trying to access in the browser**.
- [ ] Restart MagicMirror after any configuration change using `pm2 restart mm` or by stopping and starting the process manually.
- [ ] Run `pm2 logs mm` or check the terminal logs to see if MMM-Chores started the admin server (look for "Admin portal started on port XXXX").
- [ ] Use `curl http://<ip>:<port>` from another device on the same network to confirm the port is accessible.
- [ ] Run `lsof -i :<port>` (e.g. `lsof -i :5003`) to see if another process is already using that port.
- [ ] Run `hostname -I` on the Pi to find the correct IP address.
- [ ] Confirm both your browser device and the MagicMirror device are connected to the **same local network**.
- [ ] Temporarily disable firewalls (on Pi or router) that may block incoming connections on the admin port.

### For Docker users:
  - [ ] Confirm that the port is exposed with `-p 5003:5003` (or your chosen port).
  - [ ] If using `docker-compose`, check the `ports:` section includes the admin port.
  - [ ] Use `docker inspect <container>` to confirm the container is using `Bridge` or `Host` networking as needed.
- [ ] Ensure HTTPS port (`adminPort + 1`, e.g. 5004) is only used if SSL certs exist in `certs/server.crt` and `server.key`.
- [ ] Confirm `node_helper.js` is not throwing errors by checking the MagicMirror logs.
- [ ] If all else fails, try accessing `http://localhost:<port>` directly from the Raspberry Pi to rule out external network issues.

## If page starts but no tasks are created 

- [ ] Check that data.json has 
been generated under modules/MMM-Chores/ if not generat manually with touch data.json in that folder 


## Reading Logs

MMM-Chores uses MagicMirror’s built in `logger` module. Log messages are printed to the main MagicMirror log output.

- If MagicMirror is started with `npm start`, open the terminal running MagicMirror to see log entries.
- For installations managed by `pm2` you can run `pm2 logs mm` (or the name you chose for MagicMirror) to tail the log file.
- Node helper logs use the prefix `MMM-Chores` and include messages about tasks, data loading and server status.

```bash

pm2 logs mm | grep MMM-Chores

```

## Accessing the Admin Portal

1. **Default address**: `http://<mirror-ip>:5003/`
   - `5003` is the default port defined by `config.adminPort` in `config.js`.
2. **HTTPS**: If you created certificates in `certs/server.key` and `certs/server.crt`, HTTPS is available on `https://<mirror-ip>:5004/` (port `adminPort + 1`).
3. **Raspberry Pi**: Open a browser on another device on the same network and visit the address above. Make sure the Pi and your device share the same Wi‑Fi or wired network.
4. **Running on a PC**: Use the IP of that computer.
5. **Docker container**: Expose the admin port when starting the container, e.g. `docker run -p 5003:5003 ...`. Then browse to `http://<host-ip>:5003/`.

> **Caution**: The admin portal is intended for local network access only. Avoid exposing the port directly to the internet.

## Changing the Admin Port

Set `adminPort` in the module configuration inside `config/config.js`:

```js
{
  module: "MMM-Chores",
  position: "bottom_right",
  config: {
    adminPort: 5003 // change this number if you want a different port
  }
},
```

After editing `config.js`, restart MagicMirror for the change to take effect. The HTTPS port will automatically become `adminPort + 1`.

## Resolving Port Issues

If the admin portal does not start or shows an address already in use message:

1. Make sure no other service is using the port. On Linux you can run `sudo lsof -i :5003` to check.
2. If another program occupies the port, either stop that program or change `adminPort` in your configuration to a free port.
3. When running in Docker, confirm the container’s port mapping (`-p host:container`) matches your chosen `adminPort`.

## Finding the MagicMirror IP Address

Use one of the following methods on the device running MagicMirror:

- Run `hostname -I` in a terminal to list IP addresses.
- If using a Raspberry Pi with a desktop environment, open the network icon to view the current IP.

## MMM-Chores Docker Usage Guide

This section focuses on running **MMM-Chores** within a MagicMirror Docker container, covering best practices for port exposure, networking, and troubleshooting.

---

## Overview

When running MagicMirror inside Docker, the MMM-Chores admin portal runs as a separate web server inside the container on a configurable port (default `5003`). To access this portal from outside the container (your LAN or host machine), you must properly expose and map the ports.

---

## Recommended Docker Run Command

Expose **both** the MagicMirror UI port (default `8080`) and the MMM-Chores admin port (default `5003`):

```bash
docker run -d \
  --name magicmirror \
  -p 8080:8080 \       # MagicMirror web UI port
  -p 5003:5003 \       # MMM-Chores admin portal port
  -v ~/magic_mirror/config:/opt/magic_mirror/config \
  -v ~/magic_mirror/modules:/opt/magic_mirror/modules \
  your-magicmirror-image

```


## Docker Compose Example

If you use docker-compose.yml, configure ports like this:

```bash

version: "3"

services:
  magicmirror:
    image: your-magicmirror-image
    container_name: magicmirror
    ports:
      - "8080:8080"   # MagicMirror UI
      - "5003:5003"   # MMM-Chores Admin portal
    volumes:
      - ./config:/opt/magic_mirror/config
      - ./modules:/opt/magic_mirror/modules
    restart: unless-stopped

```

## Determining the Admin Portal IP

The admin portal listens on `0.0.0.0`, which means it is reachable on any IP of the host device. Once you know the device’s IP address from the previous section, open `http://<that-ip>:<adminPort>/` in your browser.

## Resolving IP Issues

- Confirm both the client device and the MagicMirror machine are on the same local network.
- Firewalls can block connections. Ensure that the chosen port is allowed through the firewall or temporarily disable the firewall for testing.
- When running in Docker, verify that the container’s network mode and port mappings allow access from the host network.

## Related Files and Paths

- **Logs**: Displayed in the MagicMirror console or via `pm2 logs` if you use pm2.
- **Admin portal static files**: `public/admin.html`, `public/admin.js` and `public/admin.css`.
- **Server code**: `node_helper.js` launches the Express server on the configured port.
- **Data storage**: `data.json` holds tasks and people. It is created automatically on first install.

Use this wiki as a quick reference whenever you need to administer your chores system or troubleshoot connectivity problems.

