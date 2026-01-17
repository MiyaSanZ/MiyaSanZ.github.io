# 🎯 Quick Start Guide

## ⚡ เริ่มต้นอย่างรวดเร็ว (5 นาที)

### Step 1: เปิดไฟล์
1. ไปที่ folder `website-portfolio`
2. คลิก**ขวา**บน `index.html`
3. เลือก **"Open with Browser"** หรือลากไปที่ Browser

✅ **ผลลัพธ์:** เว็บไซต์ของคุณควรแสดงขึ้นมา

---

## 📝 การแก้ไขข้อมูลส่วนตัว (2 นาที)

### เปลี่ยนชื่อและตำแหน่ง
เปิด `index.html` ด้วย Text Editor (Notepad, VS Code, etc.)

หาบรรทัด 23-25 และเปลี่ยน:
```html
<!-- BEFORE -->
<h1 class="profile-name">นิว</h1>
<p class="profile-title">Web Developer</p>

<!-- AFTER (ตัวอย่าง) -->
<h1 class="profile-name">John Doe</h1>
<p class="profile-title">Software Engineer</p>
```

### เปลี่ยนข้อมูลติดต่อ
บรรทัด 28-37:
```html
<a href="mailto:new@example.com">new@example.com</a>
↓ เปลี่ยนเป็น ↓
<a href="mailto:your@email.com">your@email.com</a>
```

✅ **Save ไฟล์ (Ctrl+S) แล้ว Refresh เว็บ (F5)**

---

## 🖼️ เปลี่ยนรูปโปรไฟล์ (1 นาที)

### ตัวเลือก 1: ใช้รูปส่วนตัว
1. เก็บรูปของคุณใน folder `website-portfolio` เช่น `profile.jpg`
2. หาบรรทัด 21:
   ```html
   <!-- BEFORE -->
   <img src="https://api.dicebear.com/7.x/avataaars/svg?seed=New" alt="นิว">
   
   <!-- AFTER -->
   <img src="profile.jpg" alt="Your Name">
   ```

### ตัวเลือก 2: ใช้ Avatar Generator
1. เปลี่ยน `seed=New` เป็นชื่อของคุณ:
   ```html
   <img src="https://api.dicebear.com/7.x/avataaars/svg?seed=YourName" alt="Your Name">
   ```

✅ **Refresh หน้า (F5) เพื่อเห็นผล**

---

## 📂 เพิ่มโปรเจกต์ของคุณ (3 นาที)

### หาส่วน Projects
ค้นหา "โปรเจกต์ยอดนิยม" ในบรรทัด ~140

### เปลี่ยนโปรเจกต์ที่ 1 (E-Commerce Platform)
```html
<!-- หา section นี้ -->
<div class="project-card">
    <div class="project-header">
        <h3>E-Commerce Platform</h3>        <!-- ← เปลี่ยนชื่อ -->
        <span class="project-badge">Featured</span>
    </div>
    <p class="project-description">
        แพลตฟอร์มร้านค้าออนไลน์ที่ใช้ React...  <!-- ← เปลี่ยนคำอธิบาย -->
    </p>
    <div class="project-tags">
        <span class="project-tag">React</span>      <!-- ← เปลี่ยน Tags -->
        <span class="project-tag">Node.js</span>
    </div>
    <a href="#" class="project-link">ดูโปรเจกต์ →</a>  <!-- ← เปลี่ยน URL -->
</div>
```

### ตัวอย่างจริง:
```html
<div class="project-card">
    <div class="project-header">
        <h3>My Awesome App</h3>
        <span class="project-badge">Latest</span>
    </div>
    <p class="project-description">
        This is my amazing project that does something cool
    </p>
    <div class="project-tags">
        <span class="project-tag">JavaScript</span>
        <span class="project-tag">CSS</span>
        <span class="project-tag">HTML</span>
    </div>
    <a href="https://my-awesome-app.com" class="project-link">View Project →</a>
</div>
```

✅ **Save และ Refresh**

---

## 🎨 เปลี่ยนสีธีม (2 นาที)

### วิธีที่ 1: เปลี่ยนเฉพาะสี Accent (ง่ายที่สุด)
เปิด `styles.css` และค้นหา `#00ff88` (สีเขียวนีออน)

เปลี่ยนให้กลับมาเป็นสีอื่น:
- **Cyan**: `#00d4ff`
- **Purple**: `#b366ff`
- **Pink**: `#ff0099`
- **Gold**: `#ffd700`

### วิธีที่ 2: เปลี่ยนพื้นหลัง
หาบรรทัด ~74:
```css
/* BEFORE */
body {
    background: linear-gradient(135deg, #0f0c29 0%, #302b63 50%, #24243e 100%);
}

/* AFTER - ตัวอย่าง Purple */
body {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

✅ **Save และ Refresh**

---

## ⌨️ เปลี่ยนข้อความ Typing Effect (1 นาที)

เปิด `script.js` และหาบรรทัด ~7:
```javascript
// BEFORE
const fullText = 'ผมชอบสร้างเว็บไซต์ที่ใช้งานได้ดีและมีหน้าตาที่สวยงาม';

// AFTER
const fullText = 'Your custom text here!';
```

✅ **Save และ Refresh**

---

## 🔗 เพิ่ม Social Links (2 นาที)

หาส่วน Social Links (บรรทัด ~38):

```html
<!-- เปลี่ยน href เป็น social profiles ของคุณ -->
<a href="https://github.com/yourname" class="social-btn">
<a href="https://linkedin.com/in/yourname" class="social-btn">
<a href="https://twitter.com/yourname" class="social-btn">
```

✅ **Save และ Refresh**

---

## 🌐 ปล่อยไปอินเทอร์เน็ต (5 นาที)

### GitHub Pages (ฟรี, แนะนำ)
1. สร้าง GitHub Account: https://github.com
2. สร้าง Repository ชื่อ: `username.github.io`
   - แทน `username` ด้วย GitHub username ของคุณ
3. Upload 3 ไฟล์ลงไป:
   - `index.html`
   - `styles.css`
   - `script.js`
4. รอ 1-2 นาทีแล้วเข้า: `https://username.github.io`

### Netlify (ฟรี, ง่ายกว่า)
1. ไปที่ https://netlify.com
2. Drag & drop folder `website-portfolio`
3. รับ URL ทันที เช่น `sleepy-name-123.netlify.app`

---

## ✅ Checklist ก่อนปล่อย

- [ ] เปลี่ยนชื่อ/ตำแหน่ง
- [ ] เปลี่ยนรูปโปรไฟล์
- [ ] เปลี่ยนข้อมูลติดต่อ
- [ ] เปลี่ยน Projects
- [ ] เปลี่ยน Social Links
- [ ] เปลี่ยนสี (optional)
- [ ] Test บน Mobile (เปิด DevTools Ctrl+Shift+I)

---

## 🆘 ถ้ามีปัญหา

### ปัญหา: ไม่เห็นการเปลี่ยน
**วิธีแก้:** Refresh page แบบหนัก (Ctrl+Shift+R)

### ปัญหา: Typing Effect ไม่ทำงาน
**วิธีแก้:** เปิด DevTools (F12) และดู Console สำหรับ Error

### ปัญหา: Layout ยุ่งบนมือถือ
**วิธีแก้:** ตรวจสอบ CSS ว่า Responsive ถูกต้อง

---

## 🎉 เสร็จแล้ว!

ขอแสดงความยินดี! 🎊

เว็บไซต์ของคุณพร้อมแล้ว เข้าไปดูได้ที่:
- **Local**: เปิด `index.html` ในเบราว์เซอร์
- **Online**: ปล่อยไป GitHub Pages หรือ Netlify

---

**ต้องการช่วยเหลือเพิ่มเติม?**
- ดูไฟล์ `README.md` สำหรับรายละเอียดทั้งหมด
- ค้นหาคำที่คุณต้องเปลี่ยนใน HTML ด้วย Ctrl+F
