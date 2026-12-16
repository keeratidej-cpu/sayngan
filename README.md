# สายงาน: แอปเตือนงานบนมือถือ

**ลิงก์แอป:** https://sayngan.vercel.app  (deploy อัตโนมัติจาก Vercel ทุกครั้งที่มีการ push ขึ้น main)

Firebase project: `sayngan-8a1e2`

เป็นเว็บแอป (PWA) ที่ติดตั้งลงหน้าจอโฮมของ iPhone และ Android ได้เหมือนแอปทั่วไป ใช้ **GitHub Pages** เป็นที่ฝากแอป (ฟรี) และใช้ **Firebase Firestore** เก็บงานบนคลาวด์ (แพ็กเกจฟรี Spark ก็พอ)

ทำตามขั้นตอนด้านล่างครั้งเดียว ใช้เวลาประมาณ 15 นาที

---

## 0. เรื่องความปลอดภัย (ทำก่อน)
คุณพิมพ์รหัสผ่าน Gmail ไว้ในแชต ควร **เปลี่ยนรหัสผ่าน Google ทันที** ที่ https://myaccount.google.com/security และเปิดการยืนยันตัวตนแบบ 2 ขั้นตอน

---

## 1. ฝากแอปบน GitHub Pages
1. เข้า https://github.com/new
2. ตั้งชื่อ Repository ว่า `sayngan` เลือก **Public** แล้วกด **Create repository**
3. ในหน้า repo ใหม่ กดลิงก์ **uploading an existing file**
4. แตกไฟล์ zip แล้วลาก **ไฟล์และโฟลเดอร์ทั้งหมดข้างใน** (index.html, sw.js, manifest.webmanifest, firebase-config.js, firestore.rules, โฟลเดอร์ icons, .nojekyll) มาวาง แล้วกด **Commit changes**
5. ไปที่ **Settings › Pages** ตรง *Build and deployment* เลือก Source = **Deploy from a branch**, Branch = **main** / **(root)** แล้วกด **Save**
6. รอ 1–2 นาที แอปจะอยู่ที่ `https://keeratidej-cpu.github.io/sayngan/`

ถึงขั้นนี้แอปใช้งานได้แล้ว แต่ยังเก็บงานไว้ในเครื่องเดียว ทำขั้นที่ 2 ต่อเพื่อให้ซิงก์ทุกเครื่อง

## 2. ตั้งค่า Firebase
1. เข้า https://console.firebase.google.com แล้วกด **Create a project** ตั้งชื่อ `sayngan` (จะปิด Google Analytics ก็ได้)
2. **Firestore:** เมนู Build › **Firestore Database** › Create database › เลือกตำแหน่ง `asia-southeast1 (Singapore)` › เลือก **production mode**
3. เปิดแท็บ **Rules** ลบของเดิมออก แล้ววางเนื้อหาจากไฟล์ `firestore.rules` จากนั้นกด **Publish**
4. **Authentication:** เมนู Build › **Authentication** › Get started › แท็บ Sign-in method แล้วเปิด **Google** และ **Email/Password**
5. ใน Authentication › **Settings › Authorized domains** กด Add domain แล้วใส่ `keeratidej-cpu.github.io`
6. **เอาค่าเชื่อมต่อ:** กดรูปเฟือง › Project settings › ส่วน *Your apps* กดไอคอน `</>` (Web) › ตั้งชื่อ `sayngan` › Register app แล้วจะเห็นโค้ด `const firebaseConfig = { ... }`

## 3. ใส่ค่าเชื่อมต่อในแอป
1. ใน GitHub เปิดไฟล์ `firebase-config.js` แล้วกดรูปดินสอ (Edit)
2. คัดลอกค่าแต่ละช่อง (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId) จาก Firebase มาใส่ในเครื่องหมายคำพูด
3. กด **Commit changes** แล้วรอ 1–2 นาที

ค่าพวกนี้ไม่ใช่รหัสลับ เปิดเผยได้ ข้อมูลของแต่ละคนถูกป้องกันด้วย rules ในขั้นที่ 2

## 4. ติดตั้งลงมือถือ
- **iPhone:** เปิดลิงก์ด้วย **Safari** › กดปุ่มแชร์ › **เพิ่มไปยังหน้าจอโฮม**
- **Android:** เปิดด้วย **Chrome** › เมนู ⋮ › **ติดตั้งแอป**

เปิดแอปจากไอคอน แล้วเข้าสู่ระบบด้วย Google หรืออีเมล งานที่เคยจดไว้ในเครื่องนั้นจะถูกย้ายขึ้นบัญชีให้อัตโนมัติ

---

## เรื่องการแจ้งเตือนที่ควรรู้
- เปิดได้ที่ ⋯ › ตั้งค่า › **เปิดการแจ้งเตือน** (บน iPhone ต้องติดตั้งลงหน้าจอโฮมก่อน และต้องเป็น iOS 16.4 ขึ้นไป)
- การเตือนจะเด้งเมื่อแอปเปิดอยู่หรือเพิ่งสลับไปใช้แอปอื่น ถ้าปิดแอปไปเลย เครื่องจะไม่เตือน
- ถ้าต้องการให้เตือนแน่นอนแม้ปิดแอป ให้กด **เพิ่มลง Google Calendar** ในงานนั้น หรือดาวน์โหลด **ไฟล์ปฏิทิน .ics** จากหน้าตั้งค่าไปเปิดในแอปปฏิทิน
- ถ้าอยากได้การเตือนแบบ push จากเซิร์ฟเวอร์แม้ปิดแอป ต้องใช้ Firebase Cloud Messaging ร่วมกับ Cloud Functions ซึ่งต้องเปลี่ยนเป็นแพ็กเกจ Blaze (จ่ายตามการใช้งาน) ทำเพิ่มทีหลังได้

## ถ้าเจอปัญหา
| อาการ | วิธีแก้ |
|---|---|
| เข้าสู่ระบบแล้วขึ้นว่าโดเมนนี้ยังไม่ได้เพิ่ม | ทำขั้นที่ 2 ข้อ 5 |
| ขึ้นว่ายังไม่ได้เปิดวิธีเข้าสู่ระบบนี้ | ทำขั้นที่ 2 ข้อ 4 |
| เข้าด้วย Google ในแอปบน iPhone ไม่สำเร็จ | ใช้อีเมลกับรหัสผ่านแทน (กด "สมัครใหม่" ครั้งแรก) |
| แก้ไฟล์แล้วแอปยังเหมือนเดิม | ปิดแอปแล้วเปิดใหม่ 1–2 รอบ |
| หน้าเว็บขึ้น 404 | รอ 2 นาที แล้วตรวจว่า index.html อยู่ชั้นนอกสุดของ repo |
