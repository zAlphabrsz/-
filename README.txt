# เว็บเดโม่ค้นหารหัสอุบัติการณ์ความเสี่ยง (Static)

ไฟล์หลัก: `index.html`

ข้อมูลรหัส: `data/incidents.json` (รวม 315 รายการจากเอกสารที่แนบ)

## วิธีเปิดใช้งาน
- เปิด `index.html` ได้เลย
- ถ้าบางเบราว์เซอร์ไม่ยอมโหลด `incidents.json` ตอนเปิดไฟล์ตรง ๆ ให้รันแบบ local server:
  - Python: `python -m http.server`
  - แล้วเปิด `http://localhost:8000`

## ฟอนต์
ใช้ฟอนต์ที่แนบ: `assets/fonts/BurgerDemo.ttf` ผ่านชื่อฟอนต์ CSS: `LMF Burger`


อัปเดต v3: ฝังข้อมูล incidents ไว้ใน index.html แล้ว เปิดไฟล์ตรง ๆ (file://) ได้เลย ไม่ต้องรัน server
