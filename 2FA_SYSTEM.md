# 2FA Verification System Documentation

## 🔐 ภาพรวมระบบ

ระบบนี้จัดการการยืนยัน 2FA (Two-Factor Authentication) โดยการแคปหน้าจอแล้วแสดงให้ลูกค้าเห็นและเลือกเอง

---

## 📋 ขั้นตอนการทำงาน

### 1️⃣ **ค้นหา 2FA Screen**
- เมื่อการป้อน Password สำเร็จ
- ตรวจสอบว่าเจอ `img/check2FA.png` หรือไม่
- Timeout: 30 วินาที

### 2️⃣ **แคปหน้าจอและส่งไปยังเว็บ**
```
ระบบ → detect check2FA.png
  ↓
handle_2fa_verification(device)
  ↓
บันทึกรูป: screenshots/2fa_YYYYMMDD_HHMMSS.png
  ↓
ส่งสัญญาณ: app_state.waiting_for_2fa = True
```

### 3️⃣ **ลูกค้าเลือกตำแหน่งบนเว็บ**
- เว็บแสดงรูปภาพหน้าจอ
- ลูกค้าคลิกที่เลขที่ต้องการ
- ระบบเก็บพิกัด (x, y)

### 4️⃣ **ส่งพิกัดกลับไปยังเครื่อง**
```
POST /api/submit-2fa
{
  "x": 250,
  "y": 400
}
  ↓
device.shell("input tap 250 400")
```

### 5️⃣ **รอการยืนยันเสร็จสิ้น**
- Timeout: 60 วินาที
- หากสำเร็จ → ดำเนินการขั้นตอนถัดไป
- หากหมดเวลา → ข้ามไปต่อ (continue anyway)

---

## 🔧 ฟังก์ชัน

### `handle_2fa_verification(device)`
```python
def handle_2fa_verification(device):
    """
    ตรวจสอบและแคปหน้าจอ 2FA
    
    Return:
    {
        'status': 'waiting_2fa|no_2fa|error',
        'message': str,
        'screenshot': filepath (if found)
    }
    """
```

### `process_2fa_tap(device, x, y)`
```python
def process_2fa_tap(device, x, y):
    """
    ทำการ tap ที่พิกัด x, y
    
    Args:
        device: ADB device
        x, y: coordinates from user click
        
    Return: True/False
    """
```

---

## 🌐 API Routes

### ✅ `GET /api/check-2fa`
**ตรวจสอบว่ามี 2FA หรือไม่**

**Response (waiting_2fa):**
```json
{
  "status": "waiting_2fa",
  "message": "โปรดเลือกเลข 2FA บนหน้าจอ",
  "screenshot": "data:image/png;base64,iVBORw0KG...",
  "logs": [...]
}
```

**Response (no_2fa):**
```json
{
  "status": "no_2fa",
  "message": "ไม่ต้องการการยืนยัน 2FA ขณะนี้",
  "logs": [...]
}
```

### ✅ `POST /api/submit-2fa`
**ส่งพิกัด 2FA ที่ลูกค้าเลือก**

**Request:**
```json
{
  "x": 250,
  "y": 400
}
```

**Response:**
```json
{
  "status": "ok",
  "message": "ทำการ tap สำเร็จ กรุณารอสักครู่",
  "logs": [...]
}
```

---

## 💾 State Management

### AppState properties ที่เพิ่มเติม:
```python
self.waiting_for_2fa = False      # รอการตอบสนอง 2FA
self.2fa_screenshot = None        # เส้นทางไฟล์รูป
```

---

## 📸 Screenshot Storage

```
project_root/
├── screenshots/
│   ├── 2fa_20251230_001640.png
│   ├── 2fa_20251230_001700.png
│   └── ...
```

**โฟลเดอร์ถูกสร้างอัตโนมัติ** หากยังไม่มี

---

## ⏱️ Timeouts

| ขั้นตอน | Timeout | Action |
|--------|---------|--------|
| ค้นหา 2FA | 30 วินาที | ข้ามไปหา checkphone3 |
| รอลูกค้า | 60 วินาที | ข้ามไปต่อ |

---

## 🛡️ Safety Features

✅ **Timeout protection** - ไม่ค้าง
✅ **Device reconnection check** - ตรวจสอบ device ก่อน tap
✅ **Base64 encoding** - ส่งรูปปลอดภัยผ่าน JSON
✅ **Logging** - บันทึกทุกการกระทำ
✅ **Error handling** - จัดการ exception ทั้งหมด

---

## 🎯 Usage Example

### Frontend (JavaScript)
```javascript
// 1. ตรวจสอบ 2FA
const response = await fetch('/api/check-2fa');
const data = await response.json();

if (data.status === 'waiting_2fa') {
  // 2. แสดงรูปภาพ
  document.getElementById('2fa-image').src = data.screenshot;
  
  // 3. ให้ลูกค้าคลิก
  document.getElementById('2fa-image').onclick = (e) => {
    const rect = e.target.getBoundingClientRect();
    const x = e.clientX - rect.left;
    const y = e.clientY - rect.top;
    
    // 4. ส่งพิกัด
    fetch('/api/submit-2fa', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ x, y })
    });
  };
}
```

---

**Status**: ✅ Ready for Production
**Last Updated**: 2024
