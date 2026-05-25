# blueMug Project Plan

เอกสารนี้เป็นร่างตั้งต้นสำหรับโปรเจกต์ blueMug: โปรแกรมช่วยจัดตารางสอนสำหรับโรงเรียนไทย โดยเน้นให้คนที่ไม่เชี่ยวชาญด้านการจัดตารางสอนสามารถใช้งานได้ ลดภาระครู ลดความเสี่ยงที่ความรู้ติดอยู่กับคนคนเดียว และทำให้โรงเรียนขนาดใหญ่สามารถวางแผนตารางสอนได้อย่างตรวจสอบได้

## 1. ภาพรวมปัญหา

โรงเรียนจำนวนมากยังใช้โปรแกรมเก่า ไฟล์ Excel หรือกระบวนการ manual ในการจัดตารางสอน งานนี้มักซับซ้อนมากเพราะต้องคำนึงถึงครู ห้องเรียน นักเรียน ห้องพิเศษ คาบกิจกรรม คาบว่าง ภาระงาน และข้อจำกัดเฉพาะของแต่ละโรงเรียน

ปัญหาหลักที่ต้องแก้:

- ความรู้ในการจัดตารางอยู่กับครูไม่กี่คน
- โปรแกรมเดิมใช้งานยากและส่งต่อคนใหม่ได้ยาก
- แก้ตารางหนึ่งจุดแล้วกระทบหลายจุด
- ตรวจคาบชน ครูชน ห้องชน หรือนักเรียนชนได้ยาก
- โรงเรียนไม่มีงบหรือไม่อยากพึ่งระบบราคาแพง
- ถ้าเป็นระบบเว็บ โรงเรียนหรือผู้พัฒนาอาจต้องแบกรับภาระ server, hosting, backup และ security
- ต้องรองรับบริบทโรงเรียนไทยจริง ไม่ใช่แค่ระบบตารางทั่วไป

## 2. เป้าหมายของโปรเจกต์

เป้าหมายหลักคือสร้างโปรแกรมจัดตารางสอนที่:

- ใช้งานง่ายพอให้ครูทั่วไปเริ่มใช้ได้
- ทำงานแบบ standalone/offline ได้ ไม่จำเป็นต้องออกอินเทอร์เน็ต
- รองรับโรงเรียนขนาดใหญ่ เช่น ครูประมาณ 170 คน นักเรียนประมาณ 3,000 คน และ ม.1-6 ชั้นละ 14 ห้อง
- ช่วยจัดตารางอัตโนมัติด้วย solver ที่ตรวจสอบได้
- ให้ผู้ใช้แก้มือได้ แต่ระบบต้องเตือนความขัดแย้งทันที
- บอกเหตุผลได้เมื่อจัดไม่ได้ ไม่ใช่แค่แจ้งว่า failed
- ส่งออกตารางเป็น PDF, Excel, HTML หรือไฟล์สำหรับแจกจ่ายได้
- มีระบบ backup, version history และ undo เพื่อให้คนใหม่รับช่วงงานต่อได้

## 3. หลักคิดสำคัญ

โปรเจกต์นี้ไม่ควรเป็นแค่ "AI จัดตาราง" แต่ควรเป็น "constraint scheduling app" ที่ใช้ solver จริงเป็นแกนหลัก

AI อาจช่วยในส่วนเหล่านี้:

- อ่านและแปลงไฟล์ Excel เดิม
- ช่วยผู้ใช้ตั้ง constraint ด้วยภาษาธรรมชาติ
- อธิบายว่าทำไมตารางจัดไม่ได้
- แนะนำแนวทางแก้ปัญหา เช่น ลดข้อจำกัดบางอย่างหรือเพิ่มห้องเรียน

แต่ตัวจัดตารางหลักควรใช้ deterministic/optimization solver เช่น CP-SAT, local search หรือ engine ที่ออกแบบมาสำหรับ scheduling โดยตรง เพื่อให้ผลลัพธ์ตรวจสอบซ้ำได้

## 4. กลุ่มผู้ใช้หลัก

- ครูผู้รับผิดชอบจัดตารางสอน
- หัวหน้ากลุ่มสาระ
- ฝ่ายวิชาการ
- ผู้บริหารโรงเรียน
- ครูทั่วไปที่ต้องดูตารางสอนของตัวเอง
- เจ้าหน้าที่ที่ต้องพิมพ์หรือแจกตารางเรียน

## 5. ขอบเขตเริ่มต้น

MVP ควรเริ่มจากโรงเรียนมัธยมไทย 1 โรงเรียนก่อน โดยรองรับ:

- ปีการศึกษาและภาคเรียน
- วันเรียนและจำนวนคาบต่อวัน
- ระดับชั้น ม.1-ม.6
- ห้องเรียนประจำ
- รายชื่อครู
- รายวิชา
- กลุ่มสาระ
- ห้องเรียนและห้องพิเศษ
- ภาระสอนของครูแต่ละคน
- วิชาที่ต้องเรียนติดกัน 2-4 คาบ
- คาบกิจกรรมที่ต้องล็อกทั้งโรงเรียนหรือทั้งระดับชั้น
- พักเที่ยงต่างเวลากันระหว่างกลุ่มนักเรียน
- ครูสอนร่วม
- นักเรียนเดินเรียนหรือใช้ห้องพิเศษ
- ตรวจครูชน ห้องชน ห้องเรียนชน และทรัพยากรชน

## 6. Feature Ideas

### 6.1 Data Setup

- Import ข้อมูลจาก Excel/CSV
- Template Excel มาตรฐานของโปรแกรม
- Wizard สำหรับสร้างโรงเรียนใหม่
- ตรวจข้อมูลผิดปกติก่อนจัดตาราง
- ระบบ mapping column จากไฟล์เดิม
- บันทึกข้อมูลหลายภาคเรียน
- Duplicate ภาคเรียนเดิมเพื่อใช้เป็นจุดเริ่มต้นของภาคเรียนใหม่

### 6.2 Constraint Management

- ตั้ง hard constraints และ soft constraints แยกกัน
- ล็อกคาบกิจกรรม
- ล็อกครูไม่ว่าง
- ล็อกห้องเรียนไม่ว่าง
- กำหนดจำนวนคาบต่อวิชาต่อสัปดาห์
- กำหนดวิชาที่ต้องเรียนติดกัน
- กำหนดวิชาที่ไม่ควรอยู่ท้ายวันหรือคาบแรก
- กำหนดภาระสอนสูงสุดต่อวัน
- กำหนดจำนวนคาบว่างหรือคาบติดกันของครู
- ตั้งค่าน้ำหนักความสำคัญของ soft constraints

### 6.3 Auto Scheduling

- Generate ตารางเต็มโรงเรียน
- Generate เฉพาะบางระดับชั้น
- Generate เฉพาะบางกลุ่มสาระ
- Re-solve เฉพาะส่วนที่กระทบหลังแก้มือ
- แสดง progress และสถานะระหว่างจัดตาราง
- แสดงคะแนนคุณภาพของตาราง
- แสดงรายการ constraint ที่ละเมิด
- เปรียบเทียบหลาย candidate schedules

### 6.4 Manual Editing

- Drag and drop ตาราง
- เตือน conflict แบบ realtime
- แสดงว่าการย้ายคาบหนึ่งกระทบใครบ้าง
- Undo/redo
- Lock คาบที่พอใจแล้ว
- Suggest alternative slot
- Swap คาบระหว่างครู/ห้อง/วิชา

### 6.5 Explanation and Debugging

- บอกเหตุผลเมื่อจัดไม่ได้
- แสดง constraint ที่ทำให้ติดขัด
- แนะนำวิธีแก้ เช่น เพิ่มห้อง ลดคาบล็อก หรือปลด constraint บางรายการ
- แสดง teacher load summary
- แสดง room utilization
- แสดงคาบว่างและคาบติดกันของครู
- แสดงความยุติธรรมของภาระงาน

### 6.6 Reports and Export

- ตารางสอนครู
- ตารางเรียนนักเรียน
- ตารางการใช้ห้องเรียน
- ตารางรวมทั้งโรงเรียน
- Export PDF
- Export Excel
- Export HTML แบบเปิดใน browser ได้โดยไม่ต้องมี server
- Print layout สำหรับ A4
- QR code หรือลิงก์ไฟล์สำหรับแจกจ่ายภายในโรงเรียน

### 6.7 Backup and Versioning

- Auto backup local
- Manual backup เป็นไฟล์เดียว
- Version history ของตาราง
- เปรียบเทียบตารางก่อนและหลังแก้
- Restore เวอร์ชันเก่า
- Export project file เพื่อย้ายเครื่อง

### 6.8 Usage Tracking

ต้องระวังเรื่อง privacy เพราะโปรแกรมควรทำงาน offline ได้

แนวทางที่เป็นไปได้:

- เก็บ usage log เฉพาะในเครื่องก่อน
- แสดง analytics ให้ผู้ใช้เอง เช่น ใช้เวลาจัดกี่รอบ constraint ไหน fail บ่อย
- ถ้าจะส่ง telemetry ออกนอกเครื่อง ต้องเป็น opt-in เท่านั้น
- ไม่ส่งข้อมูลครู นักเรียน ตารางสอน หรือข้อมูลโรงเรียนออกนอกเครื่องโดยไม่ยินยอม
- ถ้าไม่มีอินเทอร์เน็ต โปรแกรมต้องยังทำงานครบ

ข้อมูลที่อาจ track แบบ local:

- จำนวนครั้งที่ generate schedule
- เวลาที่ solver ใช้
- constraint ที่ fail บ่อย
- จำนวน manual edits
- จำนวน conflict ที่ถูกแก้
- feature ที่ใช้งานบ่อย เพื่อช่วยพัฒนาต่อ

## 7. Desktop App vs Web App

### Option A: Desktop App แบบ Standalone

ข้อดี:

- ไม่ต้องดูแล server
- ใช้งาน offline ได้
- โรงเรียนควบคุมข้อมูลเอง
- เหมาะกับโรงเรียนที่ internet ไม่เสถียร
- ลดภาระด้าน hosting, security และ database operation

ข้อเสีย:

- ต้องทำ installer และระบบ update
- ถ้าเครื่องพังต้องมี backup ที่ดี
- collaboration หลายคนพร้อมกันยากกว่าเว็บ
- ต้องดูแล compatibility กับ Windows/macOS

### Option B: Local-first Desktop App + Optional Sync

ข้อดี:

- เริ่มจาก offline ได้
- ในอนาคตอาจ sync ผ่านไฟล์หรือ cloud ที่โรงเรียนเลือกเอง
- ไม่บังคับให้มี server กลาง
- เหมาะกับ privacy-first approach

ข้อเสีย:

- sync logic ซับซ้อน
- ต้องออกแบบ conflict resolution

### Option C: Web App

ข้อดี:

- เข้าถึงง่าย
- collaboration ง่าย
- update ง่าย

ข้อเสีย:

- ต้องมี server
- ต้องดูแล security และ backup
- มีค่า hosting ระยะยาว
- ถ้าระบบล่ม โรงเรียนใช้งานไม่ได้
- ขัดกับเป้าหมาย standalone/offline

### แนวโน้มเริ่มต้น

เริ่มด้วย Desktop App แบบ standalone/local-first น่าจะตรงโจทย์ที่สุด แล้วค่อยเปิดทางให้ export/share/sync ภายหลัง

## 8. Update Strategy

เพราะไม่อยากเป็นเว็บ แต่ยังอยากปล่อยอัปเดตได้ ควรวางแผนตั้งแต่ต้น:

- มีหน้า About/Check for Updates
- ดาวน์โหลด update เฉพาะเมื่อผู้ใช้กดเอง หรือเปิด auto-update แบบ opt-in
- มี release channel เช่น stable และ beta
- update ต้องไม่ทำให้ไฟล์ project เก่าพัง
- มี migration version ของ project file
- มี release notes ภาษาไทย
- ถ้าโรงเรียนไม่ต่อเน็ต สามารถดาวน์โหลด installer จากเครื่องอื่นแล้วย้ายไฟล์มาติดตั้งได้

## 9. Data Model Draft

Entity หลักที่น่าต้องมี:

- School
- AcademicYear
- Term
- GradeLevel
- ClassGroup
- Teacher
- Subject
- Department
- Room
- RoomType
- TimeSlot
- Day
- Period
- LessonRequirement
- Activity
- Constraint
- Schedule
- ScheduleAssignment
- LockedAssignment
- SolverRun
- Conflict
- ExportProfile
- BackupSnapshot

## 10. Solver Notes

โจทย์นี้ควรแบ่ง constraint เป็น 2 กลุ่ม:

Hard constraints:

- ครูคนเดียวสอนสองที่พร้อมกันไม่ได้
- ห้องเดียวมีสองวิชาพร้อมกันไม่ได้
- ห้องเรียนเดียวเรียนสองวิชาพร้อมกันไม่ได้
- วิชาต้องครบจำนวนคาบ
- คาบที่ล็อกต้องอยู่ตำแหน่งเดิม
- ครูหรือห้องที่ไม่ว่างต้องไม่ถูกใช้

Soft constraints:

- ลดคาบว่างของครู
- กระจายภาระสอนให้สมดุล
- ไม่ให้วิชายากอยู่ท้ายวันมากเกินไป
- ไม่ให้ครูมีคาบติดกันหนักเกินไป
- ใช้ห้องเดิมเมื่อเป็นไปได้
- ลดการเดินเรียนไกลหรือเปลี่ยนห้องบ่อย

## 11. Research TODO

- ศึกษาโปรแกรมเก่าที่โรงเรียนใช้อยู่จริง
- เก็บตัวอย่างไฟล์ตารางสอนเดิม
- เก็บ flow การทำงานของครูผู้จัดตาราง
- เปรียบเทียบ FET, aSc Timetables, UniTime, OR-Tools, Timefold และโปรแกรมไทย
- ทดสอบ solver กับข้อมูลจำลองขนาดใกล้โรงเรียนจริง
- สรุปข้อจำกัดเฉพาะของโรงเรียนไทย
- สำรวจว่าครูต้องการ output รูปแบบไหนจริง
- ตรวจประเด็น license ถ้าจะใช้ open-source solver หรือ engine ของคนอื่น

## 12. Milestone Draft

### Phase 0: Discovery

- คุยกับครูผู้จัดตาราง
- เก็บไฟล์จริง
- ถอด constraint จริง
- ทำ data model แรก

### Phase 1: Prototype Data Tool

- สร้าง project file
- import Excel/CSV
- แสดงข้อมูลครู ห้อง วิชา ชั้นเรียน
- ตรวจข้อมูลเบื้องต้น

### Phase 2: Scheduling Engine

- สร้าง solver prototype
- generate ตารางจากข้อมูลจำลอง
- ตรวจ conflict
- แสดงเหตุผลเมื่อ fail

### Phase 3: Editor

- ตารางแบบ visual
- drag/drop
- lock คาบ
- undo/redo
- conflict warning

### Phase 4: Export and Handoff

- export PDF/Excel/HTML
- backup/restore
- version history
- document สำหรับส่งต่อคนใหม่

### Phase 5: Production Desktop App

- installer
- auto-update หรือ manual update
- local usage analytics
- settings
- release notes
- user guide ภาษาไทย

## 13. Open Questions

- จะทำเป็น Windows-only ก่อน หรือรองรับ macOS ด้วย
- framework ที่เหมาะคืออะไร เช่น Tauri, Electron, Qt, .NET, Swift/WinUI หรือ native แยก platform
- project file ควรเป็น SQLite, JSON, หรือ format อื่น
- solver ควรเริ่มจาก OR-Tools, Timefold หรือเขียน layer เอง
- จะใช้ AI ในระดับไหนโดยไม่ทำให้ระบบพึ่ง internet
- จะมี telemetry หรือไม่ ถ้ามีควร opt-in แบบไหน
- จะปล่อยเป็น free/open source หรือมี paid support
- จะให้โรงเรียนแชร์ template constraint ระหว่างกันได้อย่างไร
- จะออกแบบการ backup สำหรับครูที่ไม่ถนัดคอมอย่างไร
- จะรองรับการสอนแทนรายวันตั้งแต่แรกหรือไว้ phase หลัง

## 14. Current Product Direction

ทิศทางเริ่มต้นที่เหมาะที่สุด:

- Desktop app
- Standalone/offline-first
- ไม่ต้องมี server กลาง
- ข้อมูลอยู่ในเครื่องหรือไฟล์ project ของโรงเรียน
- มี export ที่แจกจ่ายง่าย
- มี update แบบผู้ใช้เลือกเอง
- usage tracking เป็น local-first และ privacy-first
- solver เป็นแกนหลัก AI เป็นผู้ช่วย ไม่ใช่ตัวตัดสินตาราง

## 15. Next Action

งานถัดไปที่ควรทำคือเตรียมตัวอย่างข้อมูลจริงหรือข้อมูลจำลองของโรงเรียนหนึ่งชุด แล้วทำ data model + solver benchmark ก่อนตัดสินใจ UI/framework เต็มรูปแบบ
