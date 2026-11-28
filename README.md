# Classroom Control downloads

ตัวติดตั้ง Classroom Control สำหรับ Windows x64 รุ่น 0.1.0 ดาวน์โหลดจาก [Release v0.1.0 (prerelease)](https://github.com/kackker/classroom-control-downloads/releases/tag/v0.1.0)

- **Teacher Setup** ติดตั้งบนเครื่องครู
- **Student Agent Setup** ติดตั้งโดยผู้ดูแลระบบบนเครื่องโรงเรียน

## การใช้งานและข้อจำกัด

Teacher app เปิด WSS host บนเครื่องครู และ Agent เชื่อมตรงผ่าน LAN ที่ TCP พอร์ต 8443 ต้องตั้ง server certificate/key บนเครื่องครูและ Root CA ตามเครือข่ายโรงเรียน

Student Agent แสดงไอคอน System Tray และรายการใน Start Menu/Installed apps; เปิดพร้อม Windows เมื่อผู้ใช้เข้าสู่ระบบ และผู้ใช้ปิด Agent ได้จากเมนู Tray. คำขอจับภาพหน้าจอจะแสดงให้นักเรียนอนุญาตก่อนทุกครั้ง เป็นภาพนิ่งไม่เกิน 320×180 ไม่มีการสตรีมต่อเนื่องหรือควบคุมเมาส์/คีย์บอร์ด

รุ่นนี้ยังไม่มีการยืนยันตัวตนครูหรือการเข้ารหัส end-to-end และยังไม่ได้ทดสอบการทำงานบน LAN จริง จึงไม่ควรใช้กับข้อมูลนักเรียนจริง

ไฟล์ติดตั้งยังไม่ลงลายเซ็นผู้พัฒนา Windows อาจแจ้งเตือนผู้เผยแพร่ที่ไม่รู้จัก ซอร์สโค้ดเก็บแยกใน Private repo และไม่มีอยู่ใน repo ดาวน์โหลดนี้.
