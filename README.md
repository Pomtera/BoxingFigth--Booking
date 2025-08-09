# Boxing Fight Booking System

ระบบจองตั๋วมวยออนไลน์ที่ใช้ Next.js และ Mock Data

## 🚀 การเริ่มต้นใช้งาน

### 1. ติดตั้ง Dependencies
```bash
npm install
```

### 2. รันโปรเจค Development Mode
```bash
npm run dev
```

### 3. เปิดเบราว์เซอร์
```
http://localhost:3000
```

## 👤 บัญชีทดลอง (Demo Accounts)

### ผู้ใช้ทั่วไป
- **Email:** user@example.com
- **Password:** password

### ผู้ดูแลระบบ
- **Email:** admin@example.com  
- **Password:** admin123

## 📊 คุณสมบัติ

- ✅ ระบบ Authentication แบบ Mock Data
- ✅ หน้าแรก (แสดงการแข่งขันและสนามมวย)
- ✅ ระบบหลายภาษา (ไทย, อังกฤษ, จีน)
- ✅ Responsive Design
- ✅ Mock Data สำหรับ Users, Stadiums, Fights, Bookings

## 🗂️ Mock Data

ข้อมูลจำลองทั้งหมดอยู่ในไฟล์ `src/lib/mock-data.ts`:

- **MOCK_USERS** - ข้อมูลผู้ใช้
- **MOCK_STADIUMS** - ข้อมูลสนามมวย
- **MOCK_FIGHTS** - ข้อมูลการแข่งขัน
- **MOCK_BOOKINGS** - ข้อมูลการจอง

## 🛠️ เทคโนโลยีที่ใช้

- **Framework:** Next.js 15
- **Styling:** Tailwind CSS
- **Language:** TypeScript
- **Authentication:** Mock Data (localStorage)
- **Internationalization:** next-intl

## 📂 โครงสร้างโปรเจค

```
src/
├── app/                    # Next.js App Router
│   ├── [locale]/          # หน้าต่างๆ ที่รองรับหลายภาษา
│   └── globals.css        # Global styles
├── components/            # React Components
│   ├── auth/             # Authentication components
│   ├── layouts/          # Layout components
│   └── ui/               # UI components
├── contexts/             # React Contexts
├── lib/                  # Utilities และ Mock Data
└── types/               # TypeScript type definitions
```

## 🌐 การรองรับหลายภาษา

- 🇹🇭 **ไทย** (th) - ภาษาเริ่มต้น
- 🇺🇸 **อังกฤษ** (en)
- 🇨🇳 **จีน** (zh)

ไฟล์แปลภาษาอยู่ในโฟลเดอร์ `messages/[locale]/`

## 🎯 การพัฒนาต่อ

### เพิ่มข้อมูล Mock ใหม่
แก้ไขไฟล์ `src/lib/mock-data.ts`

### เพิ่มหน้าใหม่
สร้างไฟล์ใน `src/app/[locale]/[page-name]/page.tsx`

### เพิ่ม Components
สร้างไฟล์ใน `src/components/[category]/[component-name].tsx`

### เพิ่มการแปลภาษา
เพิ่มไฟล์ JSON ใน `messages/[locale]/[namespace].json`

## 📝 การ Build และ Deploy

```bash
# Build สำหรับ production
npm run build

# Start production server
npm start

# Linting
npm run lint
```
