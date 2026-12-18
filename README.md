## ชื่อ-นามสกุล ศุภวิชญ์ กิจไพศาลศักดิ์ 6714952021

## แบบฝึกที่ 1 รูปภาพผล

<img width="1919" height="1030" alt="Screenshot 2026-12-18 120135" src="https://github.com/user-attachments/assets/cef495f6-a9df-498c-b861-56025a356441" />

---

## แบบฝึกที่ 2 รูปภาพผล

<img width="1918" height="1030" alt="Screenshot 2026-12-18 120448" src="https://github.com/user-attachments/assets/b1b275f7-a4f1-4b49-9ac0-1aeafe5ee58f" />

---
## แบบฝึกที่ 3 รูปภาพผล

<img width="1919" height="1030" alt="Screenshot 2026-12-18 121736" src="https://github.com/user-attachments/assets/62e9a746-28d8-4a06-9da9-241aa85e7938" />

---
# Homework การพัฒนาโปรแกรมฝั่งลูกข่ายร่วมกับ AI Model
## ชื่อโมเดล AI ที่ใช้ TensorFlow.js Hand Pose Detection (@tensorflow-models/hand-pose-detection): ไลบรารีหลักที่เรียก createDetector() และ estimateHands()
## Runtime แบบ mediapipe: ตั้งไว้ runtime: 'mediapipe' ไลบรารีจึงไปเรียกตัวโมเดลจริงจาก MediaPipe Hands (Legacy Solution) ในแพ็กเกจ @mediapipe/hands
## รุ่น full: ตั้งไว้ modelType: 'full' ใช้ทั้ง 2 โมเดลข้างใน คือ Palm Detection (หาฝ่ามือ) และ Hand Landmark (หา 21 จุด) ในรุ่นที่แม่นยำกว่า
## ตรวจได้สูงสุด 2 มือ (maxHands: 2)
## รายละเอียดการทำงานของแอปพลิเคชัน 
1. เปิดกล้อง (setupCamera)
เรียก navigator.mediaDevices.getUserMedia() เพื่อขอสิทธิ์ใช้เว็บแคมที่ความละเอียด 640×480 แล้วนำภาพไปแสดงใน <video> จากนั้นปรับขนาด <canvas> ให้เท่ากับวิดีโอ เพื่อใช้วาดผลทับลงไป วิดีโอกับ canvas ถูกกลับด้านด้วย CSS ให้เหมือนส่องกระจก ผู้ใช้ยกมือขวาก็เห็นมือขวาอยู่ทางขวา

2. โหลดโมเดล (loadModel)
สร้าง detector ของ MediaPipe Hands ด้วย handPoseDetection.createDetector() ตั้งค่าเป็นรุ่น full และตรวจจับได้สูงสุด 2 มือ ระหว่างโหลดจะขึ้นข้อความ "กำลังโหลดโมเดลและเปิดกล้อง..." พอโหลดเสร็จปุ่มต่าง ๆ จึงกดได้

3. ตรวจจับมือทุกเฟรม (detectLoop)
ใช้ requestAnimationFrame วนเรียก detector.estimateHands(video) ทุกเฟรม แต่ละมือที่เจอจะได้ข้อมูลดังนี้

keypoints: พิกัด (x, y) ของ 21 จุดบนมือ
handedness: มือซ้ายหรือมือขวา
score: ค่าความมั่นใจ

4. นับนิ้ว (getExtendedFingers)
ตรวจทีละนิ้วโดยเทียบระยะห่างจากตำแหน่ง keypoint

นิ้วชี้ นิ้วกลาง นิ้วนาง นิ้วก้อย นับว่า "ชู" เมื่อปลายนิ้วอยู่ห่างจากข้อมือ (จุด 0) มากกว่าข้อกลางนิ้วเกิน 10%
นิ้วโป้งพับไปทางด้านข้าง จึงเทียบระยะกับโคนนิ้วก้อย (จุด 17) แทน

ผลลัพธ์เป็นค่าจริง/เท็จ 5 ค่า เช่น [false, true, true, false, false] หมายถึงชูนิ้วชี้กับนิ้วกลาง

5. แยกท่ามือ (classifyGesture)
นำผลการนับนิ้วมาจับคู่เป็นท่า

นิ้วที่ชู	ท่า	ใช้ในเกม
ไม่มีนิ้วชู	✊ ค้อน	✓
4-5 นิ้ว	✋ กระดาษ	✓
ชี้ + กลาง	✌️ กรรไกร	✓
โป้งอย่างเดียว	👍 Thumbs up	
ชี้อย่างเดียว	☝️ ชี้	
ชี้ + ก้อย	🤘 Rock on	

6. วาดผลบนจอ (drawHand)
วาดเส้นเชื่อมข้อนิ้วเป็นโครงมือ โดยมือซ้ายเป็นสีเขียวและมือขวาเป็นสีฟ้า จุดปลายนิ้วเป็นสีแดง และเขียนชื่อท่ากับค่าความมั่นใจไว้เหนือมือ แผงด้านขวาแสดงจำนวนมือ จำนวนนิ้วรวม ท่ามือ และ FPS แบบ real-time

7. เกมเป่ายิ้งฉุบ (playRound)

ผู้ใช้กด "▶ เริ่มเล่น"
จอนับถอยหลัง 3 → 2 → 1 → ปั้ง! (ช่วงละ 0.7 วินาที)
พอนับจบ ระบบอ่านท่ามือล่าสุดของผู้เล่น
คอมพิวเตอร์สุ่มท่าจากค้อน กระดาษ กรรไกร
ตัดสินผลด้วยฟังก์ชัน judge (ค้อนชนะกรรไกร กรรไกรชนะกระดาษ กระดาษชนะค้อน)
แสดงผลแพ้ ชนะ หรือเสมอ แล้วบวกคะแนน ถ้าตรวจไม่พบท่าที่ใช้ในเกมได้ จะขึ้นให้ลองใหม่และไม่นับคะแนน

---

วิธีติดตั้งและการรันโปรแกรม
## วิธีติดตั้งและการรันโปรแกรม (Setup Instructions)

### สิ่งที่ต้องมี
- Python 3.8 ขึ้นไป
- เว็บเบราว์เซอร์ Google Chrome หรือ Microsoft Edge (เวอร์ชันล่าสุด)
- เว็บแคม
- อินเทอร์เน็ต (ใช้โหลด TensorFlow.js และโมเดล MediaPipe Hands จาก CDN ในครั้งแรก)

### ขั้นตอนที่ 1: ดาวน์โหลดโปรเจกต์
```bash
git clone <URL ของ repository นี้>
cd <ชื่อ repository>/Chapter6
```

### ขั้นตอนที่ 2: สร้าง Virtual Environment
```bash
python -m venv .venv
```

### ขั้นตอนที่ 3: เปิดใช้งาน Virtual Environment
- Windows
```bash
.venv\Scripts\activate
```
- macOS / Linux
```bash
source .venv/bin/activate
```
หากสำเร็จจะเห็น `(.venv)` แสดงอยู่หน้าบรรทัดใน Terminal

### ขั้นตอนที่ 4: ติดตั้ง requirements
```bash
pip install -r requirements.txt
```
> หมายเหตุ: โปรเจกต์นี้เป็นเว็บ (HTML + JavaScript) ไลบรารีทั้งหมดโหลดผ่าน CDN ในไฟล์ `index.html`
> จึงไม่มีแพ็กเกจ Python ให้ติดตั้งเพิ่ม (คำสั่งนี้จะทำงานผ่านโดยไม่ติดตั้งอะไร)

### ขั้นตอนที่ 5: รัน Local Server
```bash
python -m http.server 8000
```
หรือใช้ Node.js
```bash
npx http-server -p 8000
```
> ต้องเปิดผ่าน Local Server เพราะเบราว์เซอร์อนุญาตให้ใช้กล้องเฉพาะหน้าที่เปิดผ่าน `http://localhost` หรือ `https`
> ถ้าดับเบิลคลิกเปิดไฟล์ `index.html` โดยตรง กล้องจะใช้งานไม่ได้

### ขั้นตอนที่ 6: เปิดแอป
1. เปิดเบราว์เซอร์ไปที่ http://localhost:8000/index.html
2. กด **อนุญาต (Allow)** เมื่อเบราว์เซอร์ขอใช้กล้อง
3. รอจนข้อความ "กำลังโหลดโมเดลและเปิดกล้อง..." หายไป
4. ยกมือให้อยู่ในกรอบภาพ ระบบจะวาดโครงมือและแสดงท่ามือแบบ real-time
5. กด **▶ เริ่มเล่น** แล้วทำท่า ✊ ค้อน / ✋ กระดาษ / ✌️ กรรไกร ค้างไว้จนนับถอยหลังจบ
6. กด **📸 บันทึกภาพหน้าจอ** เพื่อบันทึกผลเป็นไฟล์ PNG

### สรุปคำสั่งทั้งหมด
```bash
git clone <URL ของ repository นี้>
cd <ชื่อ repository>/Chapter6
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m http.server 8000
# เปิด http://localhost:8000/index.html
```

### การแก้ปัญหาเบื้องต้น
| ปัญหา | วิธีแก้ |
|---|---|
| กล้องไม่เปิด | ตรวจว่าเปิดผ่าน `http://localhost` และกดอนุญาตให้ใช้กล้องแล้ว ปิดโปรแกรมอื่นที่ใช้กล้องอยู่ (เช่น Zoom, Teams) |
| ค้างที่ "กำลังโหลดโมเดล..." | ตรวจการเชื่อมต่ออินเทอร์เน็ต แล้วกด F12 ดูข้อความ error ในแท็บ Console |
| Port 8000 ถูกใช้งานอยู่ | เปลี่ยน port เช่น `python -m http.server 8080` แล้วเปิด http://localhost:8080/index.html |
| ตรวจจับมือไม่ค่อยได้ | เพิ่มแสงสว่าง และยกมือให้ห่างจากกล้องประมาณ 40-80 ซม. |

---

รูปภาพผลการทำงาน (Screenshots / Demo) (แนบภาพหน้าจอขณะที่โปรแกรมกำลังตรวจจับหรือทำงานสำเร็จ เพื่อให้ผู้ตรวจเห็นผลลัพธ์ได้ทันที)
<img width="1919" height="1033" alt="Screenshot 2026-12-18 123343" src="https://github.com/user-attachments/assets/66b5cbf1-b0e9-446f-9728-fadc357c8201" />
