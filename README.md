## ชื่อ-นามสกุล ศุภวิชญ์ กิจไพศาลศักดิ์

## ชื่อโมเดล AI ที่ใช้ TensorFlow.js Hand Pose Detection (@tensorflow-models/hand-pose-detection): ไลบรารีหลักที่เรียก createDetector() และ estimateHands()
Runtime แบบ mediapipe: ตั้งไว้ runtime: 'mediapipe' ไลบรารีจึงไปเรียกตัวโมเดลจริงจาก MediaPipe Hands (Legacy Solution) ในแพ็กเกจ @mediapipe/hands
รุ่น full: ตั้งไว้ modelType: 'full' ใช้ทั้ง 2 โมเดลข้างใน คือ Palm Detection (หาฝ่ามือ) และ Hand Landmark (หา 21 จุด) ในรุ่นที่แม่นยำกว่า
ตรวจได้สูงสุด 2 มือ (maxHands: 2)
รายละเอียดการทำงานของแอปพลิเคชัน (อธิบายว่าแอปนี้ทำหน้าที่อะไร มีขั้นตอนทำงานอย่างไร)
วิธีติดตั้งและการรันโปรแกรม (Setup Instructions) (เขียนสรุปคำสั่งที่ผู้ตรวจต้องใช้รันเพื่อทดสอบโปรแกรมของคุณ เช่น วิธีสร้าง venv และการติดตั้ง requirements)
รูปภาพผลการทำงาน (Screenshots / Demo) (แนบภาพหน้าจอขณะที่โปรแกรมกำลังตรวจจับหรือทำงานสำเร็จ เพื่อให้ผู้ตรวจเห็นผลลัพธ์ได้ทันที)
