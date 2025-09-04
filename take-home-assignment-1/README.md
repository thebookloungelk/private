# 🐳 WordPress on Docker with HTTPS (localhost)

This project sets up a WordPress website running on Docker with a MySQL database, served securely over **HTTPS** using a reverse proxy (NGINX) and a **self-signed certificate**.

---

## 🚀 Getting Started

### 1. Generate Self-Signed Certificates

Run the script to create SSL certs under `certs/`:

```bash
bash ./generate-self-signed-cert.sh
```

### 2. Start the Services

```bash
docker-compose up -d
```

### 3. Access WordPress

* Open 👉 [https://localhost](https://localhost)
* Browser will warn about the certificate (since it’s self-signed). Accept and continue.
* Complete the WordPress installation wizard.

---

## 🔑 Admin Access

* Once installed, log in at 👉 [https://localhost/wp-admin](https://localhost/wp-admin)
* Use the credentials you set during the installation process.

---

## 🎨 Creative Banner

As part of the task:

* Log in to `wp-admin`.
* Edit the **Home Page**.
* Upload a **banner created with Canva and AI** and make the page visually appealing.

---

## 🗂️ Project Structure

```
.
├── docker-compose.yml          # Defines WordPress, MySQL, and NGINX
├── nginx.conf                  # Reverse proxy config (redirects HTTP → HTTPS)
├── generate-self-signed-cert.sh # Script to generate SSL certs
├── certs/                      # Self-signed certificates (ignored in Git)
├── .gitignore                  # Excludes certs/
├── .dockerignore               # Excludes everything from Docker build context
└── README.md                   # This file
```

---

## ⚠️ Notes

* This project is for **local development only**.
* Self-signed certificates will show a browser warning. This is expected.
* If you face issues logging into `wp-admin`, make sure the proxy headers in `nginx.conf` include:

  ```nginx
  proxy_set_header X-Forwarded-Proto https;
  ```

---

## 🛠️ Troubleshooting

* **Database container keeps restarting?**
  → Check MySQL env vars in `docker-compose.yml`.
* **Mixed content or cookie errors?**
  → Ensure `X-Forwarded-Proto` is set to `https` in `nginx.conf`.
* **Cert errors?**
  → Delete `certs/` and re-run `generate-self-signed-cert.sh`.

---

## 💡 Assumptions

* Candidate is running on Linux/Mac/WSL with Docker installed.
* Only local access (`https://localhost`) is required, no domain setup.

---

## 🙌 Final Note

This project is part of the internship assignment.
If you couldn’t finish every step, that’s totally fine 🙂 — just be ready to walk through what you tried and learned.

```
