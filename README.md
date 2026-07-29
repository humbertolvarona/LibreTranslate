# Quick Start Guide: Installing LibreTranslate with Docker

This guide will help you deploy **LibreTranslate** on your local machine or Linux server. It is 100% private, secure, and takes less than 5 minutes using **Docker Compose**.

## 📋 Prerequisites

Before you begin, make sure you have the following installed on your Linux system:
*   [Docker](https://docker.com)
*   [Docker Compose](https://docker.com)

---

## 🚀 Step 1: Clone the Repository

Open your terminal and clone the official project repository to get the required file structure:

```bash
git clone https://github.com
cd LibreTranslate
```

---

## 🛠️ Step 2: Configure the `docker-compose.yml` File

Open the configuration file using your preferred text editor (such as `nano`):

```bash
nano docker-compose.yml
```

Delete the existing content and paste the optimized block below. This configuration defines a **specific list of target languages** to prevent startup errors and save a significant amount of hard drive space:

```yaml
version: '3'

services:
  libretranslate:
    image: libretranslate/libretranslate:latest
    container_name: libretranslate
    ports:
      - "5000:5000"
    volumes:
      - libretranslate_data:/home/libretranslate/.local
    environment:
      # Optimized language list (ISO 639-1 codes)
      - LT_LOAD_ONLY=es,en,it,pt,fr,ca,gl,eu
    restart: always

volumes:
  libretranslate_data:
```

> 💡 **Note on language selection:** This setup includes Spanish (`es`), English (`en`), Italian (`it`), Portuguese (`pt`), French (`fr`), Catalan (`ca`), Galician (`gl`), and Basque (`eu`). If you need to add more languages, simply append them to the list separated by commas.

---

## 🏃‍♂️ Step 3: Start the Container

Run the following command to launch the service in the background (detached mode):

```bash
sudo docker compose up -d
```

---

## ⏳ Step 4: Monitor Language Model Downloads (Crucial)

The first time you start the container, **the web interface will not respond immediately**. LibreTranslate will automatically download several gigabytes of translation models from Helsinki-NLP (Opus-MT).

You can monitor the actual progress using these two commands:

1.  **Check the internal logs:**
    ```bash
    sudo docker logs -f libretranslate
    ```
    *(It is completely normal for the log to seem frozen for a few minutes right after the `urllib3` warning; it is downloading files silently in the background).*

2.  **Verify network traffic (Optional):**
    To confirm the download is active and not stuck, open a separate terminal window and run:
    ```bash
    sudo docker stats libretranslate --no-stream
    ```
    If the value in the **`NET I/O`** column is steadily increasing, your download is moving along properly.

---

## 🌐 Step 5: Access the Web Interface

Once the logs print the message `Running on http://0.0.0`, open your web browser and navigate to:

*   **On your local machine:** `http://localhost:5000`
*   **From your local network / Remote server:** `http://YOUR_SERVER_IP:5000`

That's it! You now have your own self-hosted, private Google Translate alternative running locally.

---

## 🔧 Common Troubleshooting

### 1. `IndexError: list index out of range` error or endless restart loop
This error occurs if the `LT_LOAD_ONLY=` variable is left empty or is poorly formatted. Make sure to define at least two languages separated by a comma. If the container is stuck, wipe the corrupted cache data by running:
```bash
sudo docker compose down
sudo docker volume rm libretranslate_libretranslate_data
sudo docker compose up -d
```

### 2. YAML syntax error (`go-yaml load error`)
YAML files do not allow tab characters. If you run into this error, reopen your `docker-compose.yml` file and ensure you are using exclusively **regular spaces** for indentation.

