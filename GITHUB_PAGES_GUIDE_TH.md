# วิธี Upload Prototype UI ขึ้น GitHub Pages

**ไฟล์พร้อมแล้ว:** `index.html` อยู่ที่โฟลเดอร์หลักและเป็นหน้า Module 4 ส่วน `module2.html` และ `module3.html` เป็นเว็บเสริม

### 1) สร้าง Repository

1. เข้า https://github.com/new และลงชื่อเข้าใช้
2. ตั้ง Repository name เป็น `cybercrime-agentic-ai-prototype` (แก้ชื่อได้)
3. เลือก **Public** หากใช้ GitHub Free และต้องการเผยแพร่ Pages
4. กด **Create repository**

### 2) Upload ไฟล์

1. เข้า Repository ที่สร้าง
2. เลือก **Add file → Upload files**
3. แตก ZIP นี้ในเครื่องก่อน แล้วอัปโหลดไฟล์และโฟลเดอร์ด้านใน เช่น `index.html`, `module2.html`, `module3.html`, `README.md`, `.nojekyll`, `assets/` (ไฟล์ซ่อน `.nojekyll` ไม่จำเป็นต่อการเปิดเว็บ แต่ใส่ไว้ให้แล้ว)
4. กด **Commit changes**

⚠️ **อย่าอัปโหลด ZIP ไฟล์เดียว** และอย่าวาง `index.html` ซ้อนอยู่ในโฟลเดอร์อีกชั้น มิฉะนั้น Pages อาจพบ 404

### 3) เปิด GitHub Pages

1. เข้า **Settings → Pages** ของ Repository
2. ใน **Build and deployment** เลือก `Source: Deploy from a branch`
3. เลือก `main` และ `/(root)` จากนั้นกด **Save**
4. เปิดลิงก์ที่หน้า Pages แสดงเมื่อการเผยแพร่สำเร็จ

รูปแบบลิงก์จะเป็น `https://ชื่อผู้ใช้.github.io/ชื่อ-repository/`

### 4) ทดสอบก่อนส่งอาจารย์

- หน้าแรก `Module 4`: ลองกด `03 / Safety Lab` → เลือก SEC-02 → Run → ทดสอบปิด Critic
- หน้า `04 / Evaluation`: ทดลองเปรียบเทียบ Full System กับ No Critic
- หน้า `05 / Human & Audit`: ลองกรอกเหตุผลและกด Revise แล้ว Export JSON
- คลิกลิงก์ Module 2 และ Module 3 ที่ด้านล่างเว็บไซต์เพื่อดูหน้าอื่น
- เปิดในมือถือหรือ Incognito อีกครั้งเพื่อแน่ใจว่าคนอื่นเข้าถึงได้

### สิ่งที่ควรบอกอาจารย์

นี่คือ **Interactive UI Prototype แบบ Static** ที่ออกแบบมาเพื่อสาธิต Architecture, Agent Collaboration, Safety Testing และ Evaluation Protocol โดยใช้ Synthetic Data และ Rule-Based Simulation ไม่ใช่โมเดล LLM ที่ประมวลผลสด

**GitHub Pages ไม่สามารถรัน Python/Flask/SQLite Backend ได้เอง** ถ้าจะใช้ Backend ของ Module 2 จริง ต้องโฮสต์ API แยกบนบริการที่รองรับเซิร์ฟเวอร์

### แก้ปัญหาที่พบบ่อย

- **404**: ตรวจว่า `index.html` อยู่ root, Pages เปิด `main` + `/(root)` และ workflow deploy สำเร็จ
- **ไม่เห็นเมนู Pages**: ต้องมีสิทธิ์จัดการ Repository
- **GitHub Pages ไม่ได้ build code**: เว็บนี้เป็น HTML/CSS/JS ที่พร้อมเผยแพร่อยู่แล้ว เลือก Deploy from a branch ได้เลย ไม่ต้อง npm build
- **ขึ้น 404 ที่ module2.html หรือ module3.html**: ตรวจว่าทั้งสองไฟล์อัปโหลดอยู่ root ด้วย

เอกสารทางการ: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
