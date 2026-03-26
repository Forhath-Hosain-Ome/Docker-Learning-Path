# 🐳 Level 1 — Beginner
## Docker কী এবং কেন দরকার?

---

## 📖 সহজ ভাষায় বিস্তারিত ব্যাখ্যা

### Docker কী? — একটি বাস্তব উদাহরণ দিয়ে বুঝি

ধরো তুমি একটি বিরিয়ানি রান্না করলে। রান্না করার জন্য তোমার দরকার হলো — চাল, মাংস, মশলা, হাঁড়ি, চুলা। এই সব কিছু একসাথে না থাকলে বিরিয়ানি হবে না।

এখন ধরো তুমি তোমার বন্ধুকে এই রেসিপি পাঠালে। সে রান্না করতে গিয়ে দেখল তার কাছে সেই মশলা নেই, বা তার চুলা আলাদা। ফলে তার বিরিয়ানি তোমার মতো হলো না।

**Docker এই সমস্যার সমাধান করে।**

Docker দিয়ে তুমি শুধু রেসিপি না, পুরো রান্নাঘরটাই প্যাক করে পাঠাতে পারো — চুলা, হাঁড়ি, মশলা, চাল সব কিছু একসাথে। তোমার বন্ধু সেই প্যাকেট খুললেই একদম তোমার মতো বিরিয়ানি পাবে।

Software এর ভাষায় বলতে গেলে:
- তোমার **App** = বিরিয়ানি
- App চালাতে যা যা লাগে (Python, Node, Database, Library) = মশলা ও উপকরণ
- **Docker Container** = সব কিছু প্যাক করা রান্নাঘর

---

### পুরনো সমস্যা যা Docker সমাধান করে

প্রোগ্রামারদের একটি পুরনো মাথাব্যথা ছিল:

> *"আমার কম্পিউটারে চলে, তোমার কম্পিউটারে চলে না কেন?"*

এই সমস্যাটা হতো কারণ:
- এক কম্পিউটারে Python 3.8, আরেকটায় Python 3.11
- এক কম্পিউটারে Windows, আরেকটায় Linux
- এক জায়গায় একটি Library আছে, অন্য জায়গায় নেই

Docker এসে বলল: **"চিন্তা নেই, আমি সব একসাথে প্যাক করে দেব।"**

---

### Docker-এর মূল ধারণাগুলো

#### 🏗️ Image (ইমেজ)
Image হলো একটি **রেসিপি বই** বা **ব্লুপ্রিন্ট**। এতে লেখা থাকে:
- কোন Operating System লাগবে
- কোন Software install করতে হবে
- App-এর code কোথায় থাকবে
- কীভাবে App চালু হবে

Image নিজে কিন্তু চলে না। এটা শুধু একটি পরিকল্পনা।

#### 📦 Container (কন্টেইনার)
Container হলো Image থেকে তৈরি একটি **চলমান বাক্স**। যেমন:
- Image = বাড়ির নকশা
- Container = সেই নকশা থেকে তৈরি আসল বাড়ি

একটি Image থেকে তুমি যতখুশি Container চালাতে পারো।

#### 🐳 Docker Hub
Docker Hub হলো একটি **অনলাইন দোকান** যেখানে লক্ষ লক্ষ তৈরি Image পাওয়া যায়। যেমন:
- MySQL-এর Image
- Python-এর Image
- Nginx-এর Image

তোমাকে সব কিছু নতুন করে বানাতে হবে না।

---

### Docker কীভাবে কাজ করে? — সহজ চিত্র

```
তুমি                Docker                 Container
------         ---------------           ---------------
কমান্ড দাও  →  Image খোঁজে   →   Container চালু হয়
"docker run"    (Hub থেকে বা    (App চলতে শুরু করে)
                local থেকে)
```

---

### Docker Install করা

#### Linux (Ubuntu/Debian)-এ:
```bash
# প্রথমে system update করো
sudo apt update

# Docker install করো
sudo apt install docker.io -y

# Docker চালু করো
sudo systemctl start docker
sudo systemctl enable docker

# তোমার user-কে docker group-এ যোগ করো (sudo ছাড়া চালাতে)
sudo usermod -aG docker $USER

# Log out করে আবার Log in করো, তারপর:
docker --version
```

#### Windows/Mac-এ:
1. [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop) এ যাও
2. Docker Desktop download করো
3. Install করো
4. Terminal খুলে `docker --version` লিখে চেক করো

---

### প্রথম Docker কমান্ড — Hello World!

```bash
docker run hello-world
```

এই কমান্ডটি দিলে কী হবে?
1. Docker দেখবে তোমার কম্পিউটারে `hello-world` Image আছে কিনা
2. না থাকলে Docker Hub থেকে ডাউনলোড করবে
3. ডাউনলোড হলে Container চালু হবে
4. "Hello from Docker!" মেসেজ দেখাবে

---

### গুরুত্বপূর্ণ Basic কমান্ড

| কমান্ড | কী করে |
|--------|--------|
| `docker --version` | Docker-এর version দেখায় |
| `docker images` | তোমার কম্পিউটারে থাকা সব Image দেখায় |
| `docker ps` | চলমান Container দেখায় |
| `docker ps -a` | সব Container দেখায় (বন্ধ সহ) |
| `docker pull ubuntu` | Ubuntu Image ডাউনলোড করে |
| `docker run ubuntu` | Ubuntu Image থেকে Container চালায় |

---

## ✅ Tasks (১০টি)

> প্রতিটি Task করার পর output স্ক্রিনশট নাও বা নোট করো।

---

**Task 1: Docker Version চেক করো**
```bash
docker --version
docker info
```
👉 দেখো কোন version আছে এবং কতটি Container/Image আছে।

---

**Task 2: Hello World চালাও**
```bash
docker run hello-world
```
👉 Output এ "Hello from Docker!" দেখতে পাবে। পুরো message টি পড়ো।

---

**Task 3: Docker Hub থেকে Ubuntu Image টানো**
```bash
docker pull ubuntu
```
👉 কত MB ডাউনলোড হলো লক্ষ্য করো।

---

**Task 4: সব Image দেখো**
```bash
docker images
```
👉 IMAGE ID, SIZE, এবং CREATED column লক্ষ্য করো।

---

**Task 5: Ubuntu Container চালাও**
```bash
docker run -it ubuntu bash
```
👉 তুমি এখন Ubuntu Container-এর ভেতরে আছো! `ls`, `pwd` কমান্ড দিয়ে দেখো।
`exit` টাইপ করে বের হও।

---

**Task 6: চলমান Container দেখো**
```bash
# একটি terminal-এ এটি চালাও (background-এ চলবে):
docker run -d ubuntu sleep 60

# আরেকটি terminal-এ:
docker ps
```
👉 CONTAINER ID এবং STATUS column দেখো।

---

**Task 7: সব Container দেখো (বন্ধ সহ)**
```bash
docker ps -a
```
👉 EXITED status এর Container গুলো দেখো।

---

**Task 8: Nginx Web Server চালাও**
```bash
docker run -d -p 8080:80 nginx
```
👉 Browser-এ `http://localhost:8080` খোলো। Nginx-এর welcome page দেখবে।

---

**Task 9: Container বন্ধ করো**
```bash
# প্রথমে চলমান Container-এর ID দেখো
docker ps

# তারপর বন্ধ করো (ID-র প্রথম কয়েক অক্ষর দিলেই হয়)
docker stop <container_id>
```

---

**Task 10: Container মুছে ফেলো**
```bash
# বন্ধ Container মুছতে:
docker rm <container_id>

# Image মুছতে:
docker rmi hello-world
```

---

## 🌍 বাস্তব জীবনের উদাহরণ (Real-life Use Cases)

### ১. একজন Web Developer-এর গল্প
রাফি একজন web developer। সে তার laptop-এ একটি website বানাল। কিন্তু সেই website-টি server-এ deploy করতে গিয়ে সমস্যা হলো — server-এ Python version আলাদা।

Docker ব্যবহার করে রাফি সব কিছু একটি Container-এ রাখল। এখন যেকোনো server-এ সেই Container চালালেই website কাজ করে।

### ২. একটি Company-র Testing টিম
একটি company-র testing team বিভিন্ন environment-এ software test করে। Docker দিয়ে তারা এক কমান্ডেই পুরো testing environment তৈরি করতে পারে।

### ৩. শিক্ষার্থীদের Lab
University-র computer lab-এ সব student-এর কম্পিউটারে একই environment দরকার। Docker দিয়ে professor একটি Image তৈরি করে দিলেই সব student একই environment পায়।

---

## 📝 অনুশীলনের প্রশ্ন (Practice Questions)

1. Docker Image এবং Container-এর মধ্যে পার্থক্য কী? নিজের ভাষায় বলো।
2. `docker run` এবং `docker pull` কমান্ডের পার্থক্য কী?
3. `docker ps` এবং `docker ps -a` কমান্ডে কী পার্থক্য দেখলে?
4. Container-এর ভেতরে গিয়ে কী কী করা যায়?
5. কেন Container delete করার আগে stop করতে হয়?
6. `-d` flag কী কাজ করে?
7. `-p 8080:80` মানে কী?
8. Docker Hub কী এবং কেন ব্যবহার করা হয়?

---

## 🔍 নিজের আউটপুট যাচাই করার নির্দেশনা

### Professional Convention অনুযায়ী চেক করো:

✅ `docker images` চালালে নিচের মতো output আসা উচিত:
```
REPOSITORY    TAG       IMAGE ID       CREATED        SIZE
ubuntu        latest    ba6acccedd29   2 weeks ago    72.8MB
nginx         latest    605c77e624dd   3 weeks ago    141MB
```

✅ `docker ps` চালালে চলমান Container-এর list দেখা উচিত।

✅ Nginx চালিয়ে `http://localhost:8080` এ "Welcome to nginx!" page দেখা উচিত।

### সমস্যা হলে:
- `docker logs <container_id>` দিয়ে Container-এর log দেখো
- `sudo` লাগতে পারে (Linux-এ group add না করলে)
- Port conflict হলে 8080 এর বদলে 8081 ব্যবহার করো

---

> ✨ **Level 1 Beginner শেষ!** এখন তুমি জানো Docker কী, কেন দরকার, এবং basic কমান্ড কীভাবে চালাতে হয়। পরবর্তী ধাপে যাও: `mid.md`
