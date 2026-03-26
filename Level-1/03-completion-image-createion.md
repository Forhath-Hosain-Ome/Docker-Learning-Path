# 🐳 Level 1 — Completion
## Dockerfile লেখা এবং নিজের Image তৈরি করা

---

## 📖 সহজ ভাষায় বিস্তারিত ব্যাখ্যা

### Dockerfile কী?

Dockerfile হলো একটি **রেসিপি কার্ড**।

ধরো তুমি তোমার মায়ের বিরিয়ানির রেসিপি লিখে রাখলে — কী কী উপকরণ লাগবে, কীভাবে রাঁধতে হবে, কতক্ষণ রাঁধতে হবে। সেই রেসিপি কার্ড দেখে যেকেউ যেকোনো সময় একই বিরিয়ানি বানাতে পারবে।

Dockerfile-ও ঠিক তাই। এটি পড়ে Docker বুঝতে পারে:
- কোন base থেকে শুরু করতে হবে
- কী কী install করতে হবে
- code কোথায় রাখতে হবে
- কীভাবে App চালু করতে হবে

---

### Dockerfile-এর মূল Instructions (নির্দেশাবলী)

#### FROM — শুরু করো কোথা থেকে
```dockerfile
FROM ubuntu:22.04
# অথবা
FROM python:3.11
# অথবা
FROM node:18-alpine
```
প্রতিটি Dockerfile-এর প্রথম লাইন হয় `FROM`। এটি বলে কোন base image ব্যবহার করবে।

**Alpine কী?** Alpine Linux হলো অনেক ছোট Linux (মাত্র ৫MB)। Production-এ ছোট size-এর জন্য ব্যবহার হয়।

---

#### RUN — Command চালাও (Image বানানোর সময়)
```dockerfile
RUN apt update && apt install -y python3
RUN pip install flask
```
এই commands গুলো Image তৈরির সময় চলে। ফলাফল Image-এ সংরক্ষিত হয়।

---

#### COPY / ADD — ফাইল ঢোকাও
```dockerfile
COPY . /app          # তোমার সব file → Container-এর /app folder
COPY app.py /app/    # শুধু app.py copy করো
ADD archive.tar.gz /app/  # ADD zip/tar file extract করতে পারে
```

---

#### WORKDIR — কাজের ঘর ঠিক করো
```dockerfile
WORKDIR /app
# এরপরের সব command /app folder-এ চলবে
```

---

#### ENV — Environment Variable সেট করো
```dockerfile
ENV APP_PORT=5000
ENV DEBUG=false
```

---

#### EXPOSE — কোন Port ব্যবহার হবে জানাও
```dockerfile
EXPOSE 5000
# এটি documentation-এর মতো। actual mapping docker run-এ করতে হয়।
```

---

#### CMD — Container চালু হলে কী করবে
```dockerfile
CMD ["python", "app.py"]
# অথবা
CMD ["node", "server.js"]
```
শুধু একটি `CMD` থাকতে পারে। এটি Container start করলে চলে।

---

#### ENTRYPOINT — CMD-র পার্থক্য
```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
# মিলিয়ে হয়: python app.py
```
`ENTRYPOINT` override করা কঠিন, `CMD` সহজে override করা যায়।

---

### একটি সম্পূর্ণ Dockerfile উদাহরণ — Python Flask App

**ধাপ ১: প্রজেক্ট structure তৈরি করো**
```
myapp/
├── Dockerfile
├── requirements.txt
└── app.py
```

**app.py:**
```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return "<h1>🐳 আমার প্রথম Docker App!</h1>"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

**requirements.txt:**
```
flask==2.3.0
```

**Dockerfile:**
```dockerfile
# ধাপ ১: Base image নির্বাচন
FROM python:3.11-slim

# ধাপ ২: কাজের folder তৈরি করো
WORKDIR /app

# ধাপ ৩: requirements আগে copy করো (caching-এর জন্য)
COPY requirements.txt .

# ধাপ ৪: dependencies install করো
RUN pip install --no-cache-dir -r requirements.txt

# ধাপ ৫: বাকি সব file copy করো
COPY . .

# ধাপ ৬: কোন port ব্যবহার হবে
EXPOSE 5000

# ধাপ ৭: App চালু করো
CMD ["python", "app.py"]
```

---

### Image Build করো

```bash
# Dockerfile আছে এমন folder-এ যাও
cd myapp

# Image build করো
docker build -t myflaskapp:1.0 .
# -t = tag (নাম:version)
# . = Dockerfile এই folder-এ আছে

# Build হওয়া image দেখো
docker images
```

---

### .dockerignore — অপ্রয়োজনীয় file বাদ দাও

`.gitignore` এর মতো `.dockerignore` file তৈরি করো:

```
# .dockerignore
__pycache__
*.pyc
.git
.env
node_modules
*.log
```

এই file গুলো Image-এ যাবে না। Image ছোট এবং নিরাপদ থাকবে।

---

### Docker Build Cache — দ্রুত Build করো

Docker প্রতিটি instruction-কে আলাদা layer হিসেবে সংরক্ষণ করে। কোনো layer না বদলালে Docker cache ব্যবহার করে।

**ভালো প্র্যাকটিস:**
```dockerfile
# ❌ খারাপ: code বদলালেই সব pip install আবার হবে
COPY . .
RUN pip install -r requirements.txt

# ✅ ভালো: requirements না বদলালে pip install cache থেকে
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

---

### Image Tag এবং Version Management

```bash
# version tag সহ build
docker build -t myapp:1.0 .
docker build -t myapp:latest .

# আলাদা tag দাও
docker tag myapp:1.0 myapp:stable

# সব tag দেখো
docker images myapp
```

---

### Multi-stage Build — Production-ready Image

Development-এ অনেক tool লাগে যা production-এ দরকার নেই। Multi-stage build দিয়ে Production Image ছোট রাখা যায়।

```dockerfile
# Stage 1: Build
FROM node:18 AS builder
WORKDIR /app
COPY package*.json .
RUN npm install
COPY . .
RUN npm run build

# Stage 2: Production (শুধু built files নাও)
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

---

## ✅ Tasks (১৫টি)

---

**Task 1: প্রথম Dockerfile লেখো**
```bash
mkdir ~/myflaskapp && cd ~/myflaskapp

# app.py তৈরি করো
cat > app.py << 'EOF'
from flask import Flask
app = Flask(__name__)

@app.route('/')
def home():
    return "<h1>🐳 Docker দিয়ে তৈরি!</h1>"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
EOF

# requirements.txt তৈরি করো
echo "flask==2.3.0" > requirements.txt

# Dockerfile তৈরি করো (উপরের উদাহরণ দেখো)
```

---

**Task 2: Image Build করো**
```bash
docker build -t myflaskapp:1.0 .
docker images | grep myflaskapp
```
👉 Image-এর size দেখো।

---

**Task 3: তোমার তৈরি Image চালাও**
```bash
docker run --name flask1 -d -p 5000:5000 myflaskapp:1.0
# Browser-এ http://localhost:5000
```

---

**Task 4: Build cache পরীক্ষা করো**
```bash
# আবার build করো
docker build -t myflaskapp:1.1 .
# "Using cache" দেখাবে — build দ্রুত হবে

# app.py তে কিছু পরিবর্তন করো
# আবার build করো — শুধু পরিবর্তিত layer নতুন হবে
```

---

**Task 5: .dockerignore তৈরি করো**
```bash
cat > .dockerignore << 'EOF'
__pycache__
*.pyc
.git
*.log
EOF

docker build -t myflaskapp:1.2 .
```

---

**Task 6: Image History দেখো**
```bash
docker history myflaskapp:1.0
```
👉 প্রতিটি layer-এর size দেখো।

---

**Task 7: Alpine-based Image বানাও**
```dockerfile
# Dockerfile এ FROM পরিবর্তন করো:
FROM python:3.11-alpine

RUN apk add --no-cache gcc musl-dev
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```
```bash
docker build -t myflaskapp:alpine .
docker images | grep myflaskapp
# slim vs alpine size তুলনা করো
```

---

**Task 8: Environment Variable দিয়ে Dockerfile লেখো**
```dockerfile
FROM python:3.11-slim
ENV PORT=5000
ENV DEBUG=false
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE $PORT
CMD ["python", "app.py"]
```

---

**Task 9: ENTRYPOINT ব্যবহার করো**
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY . .
RUN pip install flask
ENTRYPOINT ["python"]
CMD ["app.py"]
```
```bash
docker build -t entrytest .
docker run entrytest           # python app.py চলবে
docker run entrytest --version # python --version চলবে
```

---

**Task 10: Node.js App-এর Dockerfile লেখো**
```bash
mkdir ~/mynodeapp && cd ~/mynodeapp

cat > server.js << 'EOF'
const http = require('http');
const server = http.createServer((req, res) => {
  res.writeHead(200);
  res.end('<h1>Node.js in Docker!</h1>');
});
server.listen(3000, () => console.log('Running on port 3000'));
EOF

cat > Dockerfile << 'EOF'
FROM node:18-alpine
WORKDIR /app
COPY server.js .
EXPOSE 3000
CMD ["node", "server.js"]
EOF

docker build -t mynodeapp .
docker run -d -p 3000:3000 mynodeapp
```

---

**Task 11: Image-এ Label যোগ করো**
```dockerfile
FROM python:3.11-slim
LABEL maintainer="তোমার নাম"
LABEL version="1.0"
LABEL description="আমার প্রথম Flask App"
```
```bash
docker inspect myflaskapp:1.0 | grep -A 5 Labels
```

---

**Task 12: Multi-stage Build করো**
```bash
mkdir ~/multiapp && cd ~/multiapp

cat > Dockerfile << 'EOF'
# Stage 1: builder
FROM python:3.11 AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt --target ./packages

# Stage 2: production
FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /build/packages ./packages
COPY app.py .
ENV PYTHONPATH=/app/packages
EXPOSE 5000
CMD ["python", "app.py"]
EOF

docker build -t multiapp:production .
docker images multiapp
```
👉 Size-এর পার্থক্য দেখো।

---

**Task 13: বিভিন্ন Tag দিয়ে Build করো**
```bash
docker build -t myflaskapp:1.0 .
docker build -t myflaskapp:latest .
docker tag myflaskapp:1.0 myflaskapp:stable
docker images myflaskapp
```

---

**Task 14: Image Save এবং Load করো**
```bash
# Image কে file-এ save করো
docker save myflaskapp:1.0 -o myflaskapp.tar

# অন্য কম্পিউটারে load করা যাবে:
docker load -i myflaskapp.tar
```

---

**Task 15: Image-এর সব তথ্য Inspect করো**
```bash
docker inspect myflaskapp:1.0
docker inspect myflaskapp:1.0 | grep -i "env\|cmd\|entrypoint\|workingdir"
```

---

## 🚀 Level 1 শেষ প্রজেক্টসমূহ (Knowledge Certificate)

---

### 🏆 Project 1: Personal Portfolio Website in Docker

**লক্ষ্য:** একটি HTML/CSS portfolio website Docker-এ চালাও।

```
portfolio/
├── Dockerfile
├── .dockerignore
└── html/
    ├── index.html
    └── style.css
```

**Dockerfile:**
```dockerfile
FROM nginx:alpine
COPY html/ /usr/share/nginx/html/
EXPOSE 80
```

**কাজ:**
1. একটি সুন্দর `index.html` তৈরি করো (নাম, পরিচয়, দক্ষতা)
2. `style.css` দিয়ে সাজাও
3. Image build করো: `docker build -t portfolio:1.0 .`
4. চালাও: `docker run -d -p 8080:80 portfolio:1.0`
5. Browser-এ দেখো

**✅ সফল হলে:** `http://localhost:8080` এ তোমার portfolio দেখা যাবে।

---

### 🏆 Project 2: Python Counter App with Volume

**লক্ষ্য:** একটি Python app যা visit count রাখবে, Volume-এ save করবে।

**app.py:**
```python
from flask import Flask
import os

app = Flask(__name__)
COUNTER_FILE = '/data/count.txt'

def get_count():
    if os.path.exists(COUNTER_FILE):
        with open(COUNTER_FILE) as f:
            return int(f.read())
    return 0

def save_count(n):
    os.makedirs('/data', exist_ok=True)
    with open(COUNTER_FILE, 'w') as f:
        f.write(str(n))

@app.route('/')
def index():
    count = get_count() + 1
    save_count(count)
    return f"<h1>এই page {count} বার দেখা হয়েছে!</h1>"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

**কাজ:**
1. Dockerfile লেখো
2. Volume তৈরি করো: `docker volume create counterdata`
3. চালাও: `docker run -d -p 5000:5000 -v counterdata:/data counter:1.0`
4. Browser-এ কয়েকবার refresh করো
5. Container restart করো — count কি থাকে?

**✅ সফল হলে:** Container restart করেও count থাকবে।

---

### 🏆 Project 3: MySQL + Python App (Two Containers)

**লক্ষ্য:** MySQL এবং Python app দুটি আলাদা Container-এ চালিয়ে connect করো।

**কাজ:**
```bash
# ধাপ ১: একটি network তৈরি করো
docker network create appnetwork

# ধাপ ২: MySQL চালাও
docker run --name db \
  --network appnetwork \
  -e MYSQL_ROOT_PASSWORD=pass123 \
  -e MYSQL_DATABASE=myapp \
  -v dbdata:/var/lib/mysql \
  -d mysql:8.0

# ধাপ ৩: Python app চালাও (নিচের code দিয়ে)
```

**app.py:**
```python
from flask import Flask
import mysql.connector
import os

app = Flask(__name__)

@app.route('/')
def home():
    try:
        conn = mysql.connector.connect(
            host=os.environ.get('DB_HOST', 'db'),
            user='root',
            password='pass123',
            database='myapp'
        )
        return "<h1>✅ MySQL Connection সফল!</h1>"
    except Exception as e:
        return f"<h1>❌ Error: {e}</h1>"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

**✅ সফল হলে:** Browser-এ "MySQL Connection সফল!" দেখাবে।

---

## 🌍 বাস্তব জীবনের উদাহরণ

### ১. Startup Company
একটি startup তাদের পুরো application stack (web server, API, database) Docker দিয়ে package করে। নতুন developer join করলে `docker run` দিলেই পুরো environment তৈরি।

### ২. CI/CD Pipeline
GitHub-এ code push করলে automatically Docker build হয়, test চলে, deploy হয় — সব কিছু automated।

### ৩. Microservices
Netflix, Amazon-এর মতো বড় কোম্পানি হাজার হাজার ছোট Service Docker Container-এ চালায়।

---

## 📝 অনুশীলনের প্রশ্ন

1. `RUN`, `CMD`, `ENTRYPOINT` — এই তিনটির পার্থক্য কী?
2. কেন requirements.txt আগে COPY করা ভালো প্র্যাকটিস?
3. Multi-stage build কী সুবিধা দেয়?
4. `.dockerignore` কেন জরুরি?
5. `docker build -t myapp:1.0 .` — এখানে `.` মানে কী?
6. Alpine image এত ছোট কেন?
7. Image-এর Layer কী? কেন গুরুত্বপূর্ণ?

---

## 🔍 নিজের আউটপুট যাচাই করো

✅ **Dockerfile Best Practices চেকলিস্ট:**

- [ ] `FROM` এ specific version আছে (latest না)?
- [ ] `WORKDIR` set করা আছে?
- [ ] `requirements.txt` আগে copy হচ্ছে?
- [ ] `.dockerignore` আছে?
- [ ] শুধু একটি `CMD` আছে?
- [ ] `EXPOSE` আছে?
- [ ] অপ্রয়োজনীয় software install নেই?

✅ **প্রজেক্ট সফলতার মানদণ্ড:**
- Image build error ছাড়া হয়েছে
- Container চালু হয়েছে
- Browser থেকে access হচ্ছে
- Data Volume-এ persist হচ্ছে

### Professional Convention:
```bash
# Image naming convention
username/appname:version
# যেমন: johndoe/myflaskapp:1.0.0
```

---

## 📊 Level 1 Summary — তুমি যা শিখলে

| বিষয় | শিখেছো ✅ |
|------|-----------|
| Docker কী ও কেন | ✅ |
| Image ও Container পার্থক্য | ✅ |
| Basic কমান্ড | ✅ |
| Port Mapping | ✅ |
| Volume & Data Persistence | ✅ |
| Environment Variable | ✅ |
| Dockerfile লেখা | ✅ |
| Image Build | ✅ |
| Multi-stage Build | ✅ |
| বাস্তব প্রজেক্ট | ✅ |

---

> 🎉 **অভিনন্দন! Level 1 সম্পন্ন!**
> তুমি এখন Docker-এর ভিত্তি মজবুতভাবে বুঝেছো।
> পরবর্তী লেভেলে: **Docker Compose, Networking, Registry এবং Production Deployment** শিখবে।
> 
> ➡️ **Level 2 শুরু করো!**
