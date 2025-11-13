# HIS Connect Docker Deployment

## Dockerfile Versions

### 1. **Dockerfile** (สำหรับ AlmaLinux/CentOS/RHEL)
- ไม่ใช้ BuildKit cache
- ติดตั้ง dependencies ทั้งหมด
- รองรับ Docker รุ่นเก่า

### 2. **Dockerfile.ubuntu** (สำหรับ Ubuntu/Debian)
- ใช้ BuildKit cache (build เร็วขึ้น)
- ติดตั้ง dependencies ทั้งหมด
- ต้องเปิดใช้งาน BuildKit

### 3. **Dockerfile.windows** (สำหรับ Windows)
- สำหรับ Windows containers

---

## การใช้งาน

### สำหรับ Ubuntu (แนะนำใช้ BuildKit)

```bash
cd his_connect_docker

# เปิดใช้ BuildKit
DOCKER_BUILDKIT=1 docker compose -f docker-compose.ubuntu.yml up -d --build

# หรือตั้งค่าถาวร
export DOCKER_BUILDKIT=1
docker compose -f docker-compose.ubuntu.yml up -d --build
```

### สำหรับ AlmaLinux / CentOS / RHEL

```bash
cd his_connect_docker

# Build และ run
docker compose -f docker-compose.alma.yml up -d --build
```

### สำหรับการใช้งานทั่วไป (Pull จาก registry)

```bash
cd his_connect_docker

# ใช้ไฟล์ docker-compose.yml ปกติ
docker compose up -d
```

---

## คำสั่งที่ใช้บ่อย

```bash
# ดู logs
docker compose logs -f

# Stop containers
docker compose down

# Rebuild และ restart
docker compose up -d --build

# ตรวจสอบ container
docker ps
docker logs container-his-connect-api
```

---

## Configuration

แก้ไขไฟล์ `config` ก่อนรัน:
- `HOSPCODE` - รหัสโรงพยาบาล
- `HIS_PROVIDER` - ระบบ HIS ที่ใช้
- `HIS_DB_*` - การเชื่อมต่อฐานข้อมูล
- `NREFER_APIKEY` - API Key สำหรับ nRefer
- ฯลฯ

---

## Port

- Application: `3004`
- แก้ไขใน docker-compose.yml หากต้องการเปลี่ยน port

---

## Troubleshooting

### Ubuntu: BuildKit error
```bash
# วิธีที่ 1: ใช้ตัวแปร environment
DOCKER_BUILDKIT=1 docker compose -f docker-compose.ubuntu.yml up -d --build

# วิธีที่ 2: ใช้ AlmaLinux version แทน
docker compose -f docker-compose.alma.yml up -d --build
```

### AlmaLinux: Build ช้า
```bash
# เป็นเรื่องปกติเพราะไม่มี cache
# รอให้ build เสร็จครั้งแรก ครั้งต่อไปจะเร็วขึ้น
```
