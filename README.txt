# MOON MUSIC ONLINE — คู่มือติดตั้ง

เว็บไซต์นี้ใช้ Firebase Authentication (ผู้ใช้แบบไม่ระบุตัวตน) และ Cloud Firestore เพื่อแชร์คิวเพลงแบบเรียลไทม์

## ต้องตั้งค่า 1 ครั้ง
1. เข้า https://console.firebase.google.com/ แล้วสร้างโปรเจกต์
2. เพิ่ม Web App ในโปรเจกต์ แล้วคัดลอก Firebase config
3. เปิด Authentication > Sign-in method แล้วเปิด **Anonymous**
4. เปิด Firestore Database และสร้างฐานข้อมูล
5. ใน Firestore Rules ให้วางเนื้อหาจากไฟล์ `firestore.rules`
6. ใน `index.html` ใส่ค่า `firebaseConfig` ที่ได้จาก Firebase
7. เปิดเว็บครั้งแรกผ่านโฮสต์ HTTPS (เช่น Firebase Hosting) แล้วคัดลอก UID ที่แสดงในส่วนแผงผู้ดูแล
8. นำ UID ไปแทน `ใส่_UID_ผู้ดูแล` ทั้งใน `index.html` (ADMIN_UID) และ `firestore.rules` แล้ว Publish rules อีกครั้ง
9. เผยแพร่เว็บด้วย Firebase Hosting หรือบริการ static hosting ที่รองรับ HTTPS แล้วส่งลิงก์ให้เพื่อน

## เผยแพร่ด้วย Firebase Hosting
- ติดตั้ง Firebase CLI บนคอมพิวเตอร์และเข้าสู่ระบบ
- ในโฟลเดอร์นี้รัน `firebase init hosting`
- เลือกโปรเจกต์ Firebase ของคุณ และกำหนด public directory เป็นโฟลเดอร์นี้
- เลือกไม่ต้องเขียนทับ index.html
- รัน `firebase deploy --only hosting`

## หมายเหตุสำคัญ
- ไฟล์นี้เป็น starter project; จะยังออนไลน์ไม่ได้จนกว่าจะใส่ Firebase config, ตั้งค่า Firestore และเผยแพร่เว็บ
- UID ผู้ดูแลเป็นเพียงการกำหนดสิทธิ์ในกฎฐานข้อมูล อย่าเปิดเผยสิทธิ์ผู้ดูแลให้คนอื่น
- กฎนี้ให้ผู้ใช้ที่ลงชื่อเข้าใช้แบบ anonymous อ่านคิวและส่งคำขอได้ แต่เฉพาะ UID ผู้ดูแลที่กำหนดเท่านั้นที่เล่นเพลง/ลบคำขอ/ล้างคิวได้
- การเล่นใช้ YouTube embedded player; บางวิดีโออาจปิดการฝังหรือมีข้อจำกัด/โฆษณาตามนโยบาย YouTube
- โปรดเคารพลิขสิทธิ์และข้อกำหนดการใช้งานของ YouTube
