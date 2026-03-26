# 🐳 Level 1 — Mid
## Container জীবনচক্র, Port, Volume এবং Environment Variable

---

## 📖 সহজ ভাষায় বিস্তারিত ব্যাখ্যা

### Container-এর জীবনচক্র (Lifecycle)

Container-এর একটি জীবনচক্র আছে, ঠিক যেমন একটি গাছের জন্ম থেকে মৃত্যু পর্যন্ত আছে।

```
Image  →  Created  →  Running  →  Stopped  →  Removed
(বীজ)    (অঙ্কুর)   (বেড়ে ওঠা)   (শুকিয়ে)    (মাটিতে মেশা)
```

একটি Container এই ধাপগুলো পার করে:
1. **Created**: `docker create` — Container তৈরি হয়েছে কিন্তু চালু হয়নি
2. **Running**: `docker start` বা `docker run` — Container চলছে
3. **Paused**: `docker pause` — সাময়িক বন্ধ (memory-তে আছে)
4. **Stopped**: `docker stop` — বন্ধ হয়ে গেছে
5. **Removed**: `docker rm` — সম্পূর্ণ মুছে গেছে

---

### Port Mapping — বাইরের জগতের সাথে সংযোগ

Container একটি বদ্ধ বাক্সের মতো। বাইরে থেকে সরাসরি ভেতরে ঢোকা যায় না।

**বাস্তব উদাহরণ:**
ধরো একটি অফিস বিল্ডিং (Container)। বিল্ডিং-এর ভেতরে অনেক ঘর আছে। বাইরের মানুষ সরাসরি কোনো ঘরে ঢুকতে পারে না। তাদের রিসেপশনে (Port) আসতে হয়।

```
তোমার Browser          Docker           Container
(localhost:8080)  →  port mapping  →  (port 80 এ Nginx)
    বাইরের দরজা          করিডোর           ভেতরের ঘর
```

Port mapping সিনট্যাক্স: `-p বাইরের_port:ভেতরের_port`

```bash
docker run -p 8080:80 nginx
# বাইরের 8080 port → Container-এর 80 port
```

---

### Volume — Data সংরক্ষণ করা

**সমস্যা:** Container বন্ধ হলে সব data মুছে যায়।

**বাস্তব উদাহরণ:** ধরো তুমি একটি hotel room-এ (Container) থাকো। Room checkout করলে তোমার রেখে যাওয়া সব জিনিস পরিষ্কার হয়ে যায়। পরের বার এলে খালি room পাবে।

Volume হলো hotel-এর locker। Room checkout করলেও locker-এ রাখা জিনিস থাকে।

**Volume ব্যবহারের ৩টি পদ্ধতি:**

#### পদ্ধতি ১: Named Volume (Docker নিজে manage করে)
```bash
docker volume create mydata
docker run -v mydata:/app/data nginx
```

#### পদ্ধতি ২: Bind Mount (তোমার folder directly)
```bash
docker run -v /home/user/myfiles:/app/data nginx
# তোমার কম্পিউটারের folder → Container-এর folder
```

#### পদ্ধতি ৩: Anonymous Volume (temporary)
```bash
docker run -v /app/data nginx
# Docker নিজেই একটি random নামে volume তৈরি করবে
```

---

### Environment Variable — গোপন তথ্য পাস করা

App-এ অনেক সময় password, API key, database URL দরকার হয়। এগুলো code-এ লেখা নিরাপদ না।

**বাস্তব উদাহরণ:** তালার চাবি (password) সরাসরি দরজায় ঝুলিয়ে রাখো না। আলাদা রাখো।

```bash
# -e flag দিয়ে Environment Variable পাস করো
docker run -e MYSQL_ROOT_PASSWORD=mypassword -e MYSQL_DATABASE=mydb mysql

# .env file থেকেও পড়া যায়
docker run --env-file .env mysql
```

Container-এর ভেতরে এই variable গুলো `env` কমান্ড দিয়ে দেখা যায়।

---

### Container Naming — নাম দিয়ে সহজে চেনো

```bash
# Container-কে নাম দাও
docker run --name mywebserver -d nginx

# এখন ID-র বদলে নাম ব্যবহার করো
docker stop mywebserver
docker start mywebserver
docker logs mywebserver
```

---

### Docker Logs — Container কী করছে দেখো

```bash
docker logs mywebserver          # সব log দেখো
docker logs -f mywebserver       # live log দেখো (Ctrl+C বের হতে)
docker logs --tail 20 mywebserver # শেষ ২০ লাইন দেখো
```

---

### Container-এর ভেতরে Command চালানো

```bash
# চলমান Container-এর ভেতরে যাও
docker exec -it mywebserver bash

# একটি নির্দিষ্ট command চালাও
docker exec mywebserver ls /var/www/html

# Container-এর কোনো file দেখো
docker exec mywebserver cat /etc/nginx/nginx.conf
```

---

### Container Copy — ফাইল আদান-প্রদান

```bash
# Container থেকে তোমার কম্পিউটারে file copy
docker cp mywebserver:/etc/nginx/nginx.conf ./nginx.conf

# তোমার কম্পিউটার থেকে Container-এ file copy
docker cp ./myfile.html mywebserver:/var/www/html/
```

---

### Cleanup Commands — পরিষ্কার রাখো

```bash
# বন্ধ Container সব মুছো
docker container prune

# ব্যবহার না হওয়া Image সব মুছো
docker image prune

# সব কিছু (Container, Image, Volume, Network) পরিষ্কার
docker system prune -a

# কত জায়গা ব্যবহার হচ্ছে দেখো
docker system df
```

---

## ✅ Tasks (১৫টি)

---

**Task 1: Container-কে নাম দিয়ে চালাও**
```bash
docker run --name webserver -d -p 8080:80 nginx
docker ps
```
👉 NAMES column-এ "webserver" দেখাবে।

---

**Task 2: Container-এর ভেতরে ঢুকে কাজ করো**
```bash
docker exec -it webserver bash
# ভেতরে ঢুকে:
ls /var/www/html
cat /etc/nginx/nginx.conf
exit
```

---

**Task 3: একটি HTML file তৈরি করে Container-এ copy করো**
```bash
# তোমার কম্পিউটারে একটি file তৈরি করো
echo "<h1>আমার প্রথম Docker App!</h1>" > index.html

# Container-এ copy করো
docker cp index.html webserver:/var/www/html/index.html

# Browser-এ দেখো
# http://localhost:8080
```

---

**Task 4: Container Log দেখো**
```bash
docker logs webserver
docker logs -f webserver
# Ctrl+C দিয়ে বের হও
```

---

**Task 5: Container Stop, Start, Restart করো**
```bash
docker stop webserver
docker ps         # দেখো: চলছে না
docker ps -a      # দেখো: EXITED
docker start webserver
docker restart webserver
```

---

**Task 6: Environment Variable দিয়ে MySQL চালাও**
```bash
docker run --name mydb \
  -e MYSQL_ROOT_PASSWORD=secret123 \
  -e MYSQL_DATABASE=testdb \
  -d mysql:8.0

docker logs mydb
# "ready for connections" দেখা গেলে সফল
```

---

**Task 7: MySQL Container-এ ঢুকে database দেখো**
```bash
docker exec -it mydb mysql -u root -psecret123
# ভেতরে:
SHOW DATABASES;
exit
```

---

**Task 8: Volume তৈরি করো**
```bash
docker volume create myvolume
docker volume ls
docker volume inspect myvolume
```
👉 Mountpoint path কোথায় সেটা দেখো।

---

**Task 9: Volume সহ Container চালাও**
```bash
docker run --name voltest \
  -v myvolume:/data \
  -it ubuntu bash

# Container-এর ভেতরে:
echo "আমি volume-এ আছি!" > /data/test.txt
cat /data/test.txt
exit

# Container মুছে ফেলো
docker rm voltest

# নতুন Container-এ একই volume লাগাও
docker run --name voltest2 -v myvolume:/data -it ubuntu bash
# ভেতরে দেখো:
cat /data/test.txt  # আগের লেখা এখনো আছে!
exit
```

---

**Task 10: Bind Mount ব্যবহার করো**
```bash
# তোমার কম্পিউটারে একটি folder তৈরি করো
mkdir ~/mywebsite
echo "<h1>Bind Mount Test!</h1>" > ~/mywebsite/index.html

# Bind mount দিয়ে nginx চালাও
docker run --name bindtest \
  -p 8081:80 \
  -v ~/mywebsite:/usr/share/nginx/html \
  -d nginx

# Browser-এ http://localhost:8081 দেখো
# এখন ~/mywebsite/index.html edit করো এবং page refresh করো!
```

---

**Task 11: Container Stats দেখো**
```bash
docker stats --no-stream
# CPU, Memory, Network usage দেখায়
```

---

**Task 12: Container Inspect করো**
```bash
docker inspect webserver
# সব তথ্য JSON format-এ দেখাবে
docker inspect webserver | grep IPAddress
```

---

**Task 13: Port Conflict এড়াও**
```bash
# দুটি আলাদা port-এ nginx চালাও
docker run --name web1 -d -p 8080:80 nginx
docker run --name web2 -d -p 8081:80 nginx
docker ps
```

---

**Task 14: Container-এর ভেতরে file তৈরি করো এবং বাইরে copy করো**
```bash
docker exec webserver bash -c "echo 'test content' > /tmp/output.txt"
docker cp webserver:/tmp/output.txt ./output.txt
cat output.txt
```

---

**Task 15: পরিষ্কার করো**
```bash
docker stop webserver web1 web2 bindtest mydb voltest2
docker rm webserver web1 web2 bindtest mydb voltest2
docker volume rm myvolume
docker system df
```

---

## 🌍 বাস্তব জীবনের উদাহরণ

### ১. Database Backup with Volume
একটি production MySQL database চলছে Volume-এ। রাতে automatic backup হয়। Container crash করলেও data নিরাপদ।

### ২. Local Development
Developer তার code folder টি Bind Mount করে Container-এ দেয়। Code পরিবর্তন করলেই Container-এ real-time update হয়। আলাদা করে restart লাগে না।

### ৩. Environment-specific Configuration
একই App development-এ `DB_HOST=localhost`, production-এ `DB_HOST=prod-server.com` — শুধু Environment Variable বদলে দিলেই হয়।

---

## 📝 অনুশীলনের প্রশ্ন

1. Container বন্ধ হলে কেন data হারিয়ে যায়? Volume কীভাবে এটি সমাধান করে?
2. Named Volume এবং Bind Mount-এর মধ্যে কোনটি কখন ব্যবহার করবে?
3. `-p 3000:3000` কমান্ডের অর্থ কী?
4. `docker exec -it` এর `-it` flag কী মানে?
5. Environment Variable কেন code-এ সরাসরি না লিখে আলাদা পাস করা ভালো?
6. `docker logs -f` কমান্ড কখন কাজে লাগে?
7. একটি Container-এ কি একাধিক port map করা যায়?

---

## 🔍 নিজের আউটপুট যাচাই করো

✅ Task 9 করার পর Container delete করেও Volume-এ data থাকা উচিত।

✅ Task 10 করার পর host-এ file edit করলে Browser-এ সাথে সাথে দেখা যাওয়া উচিত।

✅ `docker inspect webserver` দিলে নিচের মতো output আসা উচিত:
```json
[{
    "Id": "abc123...",
    "Name": "/webserver",
    "NetworkSettings": {
        "IPAddress": "172.17.0.2"
    }
}]
```

### সাধারণ সমস্যা ও সমাধান:
- **Port already in use**: অন্য Container বা service সেই port ব্যবহার করছে। অন্য port ব্যবহার করো।
- **Volume not found**: `docker volume ls` দিয়ে check করো।
- **Permission denied**: Linux-এ `sudo` ব্যবহার করো অথবা docker group-এ যোগ করো।

---

> ✨ **Level 1 Mid শেষ!** এখন তুমি Container-এর পুরো lifecycle, Port mapping, Volume এবং Environment Variable সম্পর্কে জানো। পরবর্তী ধাপ: `completion.md`
