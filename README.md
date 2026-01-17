# 🚀 Personal Portfolio Website

สวัสดี! ยินดีต้อนรับสู่เว็บโปรไฟล์ส่วนตัวที่ออกแบบด้วยความเป็นมืออาชีพ

## ✨ ฟีเจอร์

- 🎨 **Glassmorphism Design** - ดีไซน์สมัยใหม่พร้อมเอฟเฟกต์เบลอ
- 📱 **Responsive Layout** - ปรับตัวได้ดีบนทุกอุปกรณ์ (Desktop, Tablet, Mobile)
- ⌨️ **Typing Effect** - เอฟเฟกต์พิมพ์ข้อความอัตโนมัติ
- 📊 **Contribution Graph** - กราฟบันทึกผลงาน GitHub Style
- 🎯 **Smooth Animations** - ภาพเคลื่อนไหวที่นุ่มนวล
- 🔗 **Project Showcase** - ส่วนแสดงผลงาน 4 โปรเจกต์
- 🌐 **SEO Friendly** - เข้าใจง่ายสำหรับ Search Engines

## 📁 โครงสร้างไฟล์

```
website-portfolio/
├── index.html          # ไฟล์หลัก (HTML Structure)
├── styles.css          # ไฟล์สไตล์ (CSS Styling)
├── script.js           # ไฟล์ JavaScript (Interactivity)
└── README.md          # ไฟล์คำอธิบาย (นี่เอง)
```

## 🚀 วิธีการใช้งาน

### 1. **เปิดไฟล์**
   - เปิด `index.html` ในเว็บเบราว์เซอร์ของคุณ
   - สามารถคลิกขวาและเลือก "Open with Browser" หรือลากไฟล์ลงบน Browser

### 2. **ตรวจสอบการทำงาน**
   - เว็บไซต์ควรแสดงผล Sidebar ด้านซ้ายและ Main Content ด้านขวา
   - เมื่อโหลดเสร็จ ข้อความใน Hero Section ควรพิมพ์เองเรื่อย ๆ
   - Contribution Graph ควรแสดงผลเป็นตารางสี่เหลี่ยมเล็ก ๆ

### 3. **ปรับแต่งข้อมูลส่วนตัว**
   แก้ไข `index.html` และเปลี่ยนข้อมูลตามนี้:

   ```html
   <!-- บรรทัด 23: ชื่อ -->
   <h1 class="profile-name">นิว</h1>

   <!-- บรรทัด 24: ตำแหน่ง -->
   <p class="profile-title">Web Developer</p>

   <!-- บรรทัด 25: ประวัติส่วนตัว -->
   <p class="profile-bio">ข้อความของคุณที่นี่</p>

   <!-- บรรทัด 28-37: ข้อมูลติดต่อ -->
   <a href="mailto:your-email@example.com">your-email@example.com</a>
   <a href="tel:+66812345678">+66 (81) 234-5678</a>
   ```

### 4. **เปลี่ยนรูปโปรไฟล์**
   แก้ไข URL รูปในบรรทัด 21:
   ```html
   <img src="https://api.dicebear.com/7.x/avataaars/svg?seed=New" alt="นิว">
   ```
   
   ตัวเลือก:
   - ใช้รูปส่วนตัวของคุณ: `src="path/to/your/image.jpg"`
   - ใช้ Avatar Generator: เปลี่ยน `seed=New` เป็นชื่อของคุณ

### 5. **เพิ่ม/แก้ไข Projects**
   ค้นหา "Project Cards" ใน `index.html` (ประมาณบรรทัด 145-185) และแก้ไข:

   ```html
   <div class="project-card">
       <div class="project-header">
           <h3>ชื่อโปรเจกต์ของคุณ</h3>
           <span class="project-badge">Featured</span>
       </div>
       <p class="project-description">คำอธิบายโปรเจกต์...</p>
       <div class="project-tags">
           <span class="project-tag">React</span>
           <span class="project-tag">Node.js</span>
       </div>
       <div class="project-stats">
           <span>⭐ 100</span>
           <span>🍴 20</span>
       </div>
       <a href="https://your-project-url.com" class="project-link">ดูโปรเจกต์ →</a>
   </div>
   ```

### 6. **เปลี่ยนข้อความ Typing Effect**
   แก้ไข `script.js` บรรทัด 7:
   ```javascript
   const fullText = 'ข้อความใหม่ของคุณที่นี่';
   ```

### 7. **เปลี่ยนสีธีม**
   แก้ไข `styles.css` และเปลี่ยนค่า CSS Variables:
   
   ```css
   body {
       background: linear-gradient(135deg, #color1 0%, #color2 50%, #color3 100%);
   }
   ```

   สี Accent (สีเขียวนีออน):
   ```css
   .profile-name {
       color: #00ff88;  /* เปลี่ยนเป็นสีอื่น */
   }
   ```

## 🎨 สีที่แนะนำ

### Dark Mode with Neon Green (ปัจจุบัน)
- Background: `#0f0c29`, `#302b63`, `#24243e`
- Accent: `#00ff88`, `#00ffaa`

### Alternative: Pastel Purple-Blue
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Alternative: Dark with Cyan
```css
background: linear-gradient(135deg, #1a1a2e 0%, #0f3460 50%, #16213e 100%);
```
เปลี่ยน Accent เป็น `#00d4ff`

## 🛠️ การปรับแต่งขั้นสูง

### การปรับปรุง Typing Effect
แก้ไข `script.js` บรรทัด 8:
```javascript
const typingSpeed = 50;  // ลด = พิมพ์เร็วขึ้น, เพิ่ม = พิมพ์ช้าลง
```

### การปรับปรุง Animation Timing
แก้ไข `styles.css` การค้นหา `@keyframes`:
```css
animation: slideInLeft 0.6s ease;  /* เปลี่ยน 0.6s เป็นค่าอื่น */
```

### การเพิ่ม Social Links
แก้ไข `index.html` ส่วน Social Links (บรรทัด 38-64):
```html
<a href="https://facebook.com/yourprofile" class="social-btn" title="Facebook">
    <!-- SVG icon -->
</a>
```

## 📱 Responsive Breakpoints

- **Desktop**: > 1024px (2 columns)
- **Tablet**: 768px - 1024px (1 column)
- **Mobile**: < 768px (Stacked layout)

## ⚡ Performance Tips

1. **ปรับปรุงภาพ**
   - ใช้รูปที่มีขนาดเล็ก (< 500KB)
   - ใช้ WebP format ถ้าเป็นไปได้

2. **Cache Busting**
   - เพิ่ม query string เมื่ออัปเดต CSS/JS:
     ```html
     <link rel="stylesheet" href="styles.css?v=1.1">
     ```

3. **Minify Files**
   - ใช้ Online Tool เมื่ออัปโหลด Production

## 🌐 การปล่อย Online

### Option 1: GitHub Pages (ฟรี)
```bash
1. Create repository: "username.github.io"
2. Upload index.html, styles.css, script.js
3. Visit: https://username.github.io
```

### Option 2: Netlify (ฟรี)
```bash
1. Go to netlify.com
2. Drag & drop folder
3. Get live URL
```

### Option 3: Vercel (ฟรี)
```bash
1. Go to vercel.com
2. Import project
3. Auto-deploy
```

## 🐛 Troubleshooting

### ปัญหา: ไม่เห็น Glassmorphism Effect
- ตรวจสอบว่า Browser สนับสนุน `backdrop-filter`
- ลองใช้ Chrome, Edge, Safari เวอร์ชั่นล่าสุด

### ปัญหา: Typing Effect ไม่ทำงาน
- เปิด Developer Console (F12) และดู Error
- ตรวจสอบว่า `script.js` loaded ถูกต้อง

### ปัญหา: Layout ไม่ Responsive
- ตรวจสอบ Viewport Meta Tag ในบรรทัด 5 ของ HTML
- Refresh Page (Ctrl+Shift+R)

### ปัญหา: รูปไม่แสดง
- ตรวจสอบ URL รูปว่าถูกต้อง
- ถ้าใช้ Local File ตรวจสอบ Path

## 📚 Resources

- [Google Fonts - Kanit](https://fonts.google.com/specimen/Kanit)
- [MDN Web Docs - CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [JavaScript.info](https://javascript.info/)
- [Can I use](https://caniuse.com/) - Browser Support Checker

## 📝 License

FREE to use and modify for personal or commercial purposes.

---

**Happy Coding! 🎉**

หากมีข้อสงสัย สามารถดู DevTools (F12) เพื่อ Debug ได้
