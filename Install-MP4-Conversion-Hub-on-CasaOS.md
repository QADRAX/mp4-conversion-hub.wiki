# 📋 Requirements

Make sure you have the following:

* CasaOS installed and running
* Terminal or SSH access to your CasaOS machine
* Docker installed (comes by default with CasaOS)

### 1️⃣ Open the CasaOS UI

Navigate to your CasaOS dashboard in the browser.

### 2️⃣ Click on install custom app

![image](https://github.com/user-attachments/assets/f425a544-1be2-4610-8386-c2e440879848)

Click “Manual Install”
Click Manual Install at the bottom of the App Store page.

### 3️⃣ Fill in the App Info

Fill in Docker and App Info:

![image](https://github.com/user-attachments/assets/ffb57431-1ade-41b8-9fc6-fffe8c77cafa)

| Field | Value |
|--|--|
| **Docker Image** | `qadraxdev/mp4-conversion-hub` |
| **Tag** | `latest` |
| **Title** | `MP4 Conversion Hub` |
| **Web UI** | `http://{your_server_ip}:3000/` |

Port mapping:

![image](https://github.com/user-attachments/assets/26bb40b6-fa24-441e-ab8f-e3a340512d2c)

| Host Port | Container Port | Protocol |
|--|--|--|
| {APP_PORT} | 3000 | TCP |

Set the Volumes:

![image](https://github.com/user-attachments/assets/f753bdd2-0873-4c8c-82d4-86515ccebfca)

| Host Path | Container Path |
|--|--|
| `/DATA/input` | `/input` |
| `/DATA/output` | `/output` |

Add Environment Variables:

![image](https://github.com/user-attachments/assets/3f830ed0-5e34-4405-96a9-1c887d84c536)

```env
ADMIN_USER=admin
ADMIN_PASSWORD=changeme
AUTH_RATE_LIMIT_COOLDOWN_MINUTES=5
AUTH_RATE_LIMIT_MAX_ATTEMPTS=3
CONCURRENCY=1
CORS_ALLOWED_ORIGINS=*
GENERAL_RATE_LIMIT_COOLDOWN_MINUTES=1
GENERAL_RATE_LIMIT_MAX_ATTEMPTS=100
TRUST_PROXY=false // or use your ngnix ip!!
UPLOAD_RATE_LIMIT_COOLDOWN_MINUTES=1
UPLOAD_RATE_LIMIT_MAX_ATTEMPTS=5
UPLOAD_SIZE_LIMIT_MB=3000
VIDEO_CRF=28
VIDEO_ENCODING_PRESET=ultrafast
```
###  ✅ Done!

You're now ready to start uploading and converting videos using MP4 Conversion Hub.

![image1](https://github.com/user-attachments/assets/1facaf75-f1ff-4016-8184-8f6b49d6c8f8)

![image2](https://github.com/user-attachments/assets/df282439-83dc-416b-bafe-84bc51e6ec7d)

![image](https://github.com/user-attachments/assets/f096b811-ac52-4818-903d-ab76820b1b33)

