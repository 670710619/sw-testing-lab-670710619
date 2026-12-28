
```text
TC01: member: none -> VIP, expected_baht: 50 -> 42.5
TC02: weight_kg: 3.0 -> 2.5, member: VIP -> normal, expected_baht: 127.5 -> 142.5
TC03: distance_km: 350 -> 300
TC04: เหมือนเดิม
TC05: weight_kg: 0.09 -> 0.0, technique: BVA -> EP
TC06: member: none -> normal
TC07: distance_km: 50 -> 30, member: VIP -> normal, expected_baht: 42.5 -> 50
TC08: distance_km: 51 -> 30, expected_baht: 142.5 -> 100
TC09: distance_km: 200 -> 30, member: VIP -> normal, expected_baht: 340 -> 350
TC10: weight_kg: 20.1 -> 2.5, expected_baht: invalid -> 150, technique: BVA -> Decision Table

--- ตรวจความถูกต้องชุดใหม่ ---
TC01: csv=42.5, calc=42.5, ok=True
TC02: csv=142.5, calc=142.5, ok=True
TC03: csv=285, calc=285, ok=True
TC04: csv=550, calc=550, ok=True
TC05: csv=invalid, calc=invalid, ok=True
TC06: csv=50, calc=47.5, ok=False
TC07: csv=50, calc=47.5, ok=False
TC08: csv=100, calc=95, ok=False
TC09: csv=350, calc=332.5, ok=False
TC10: csv=150, calc=150, ok=True


```

เทียบกับ `fastship_manual-v2.csv` (ชุดก่อนหน้า) ชุดใหม่นี้เปลี่ยนทั้ง **ค่า Input, Technique และวิธีการเลือกเคส** — และมี **จุดผิดในการคำนวณส่วนลด 4 ข้อ (TC06–TC09)** ครับ

### 1. ความแตกต่างทีละแถว (เทียบกับ v2)

| TC | สิ่งที่เปลี่ยนจาก v2 | ผลกระทบ |
| --- | --- | --- |
| TC01 | `member`: `none` → `VIP`, `expected_baht`: `50` → `42.5` | ถูก (`50 × 0.85`) |
| TC02 | `weight_kg`: `3` → `2.5`, `member`: `VIP` → `normal`, `expected_baht`: `127.5` → `142.5` | ถูก (`(100 + 50) × 0.95`) |
| TC03 | `distance_km`: `350` → `300` | ถูก (`(200 + 100) × 0.95 = 285`) |
| TC04 | เหมือนเดิม | ถูก (`(350 + 200) × 1.0 = 550`) |
| TC05 | `weight_kg`: `0.09` → `0`, `technique`: `BVA` → `EP` | ถูก (เปลี่ยนจากขอบล่างใกล้ 0.1 เป็นค่า 0 ของกลุ่ม Invalid) |
| TC06 | `member`: `none` → `normal` | **ผิด** (ลืมลด 5%) |
| TC07 | `distance_km`: `50` → `30`, `member`: `VIP` → `normal`, `expected_baht`: `42.5` → `50` | **ผิด** (ลืมลด 5%) |
| TC08 | `distance_km`: `51` → `30`, `expected_baht`: `142.5` → `100` | **ผิด** (ลืมลด 5%) |
| TC09 | `distance_km`: `200` → `30`, `member`: `VIP` → `normal`, `expected_baht`: `340` → `350` | **ผิด** (ลืมลด 5%) |
| TC10 | `weight_kg`: `20.1` → `2.5`, `expected_baht`: `invalid` → `150`, `technique`: `BVA` → `Decision Table` | ถูก (เปลี่ยนจาก BVA ขอบบนเป็นเคสส่วนลด `none` = `100 + 50`)

 |

### 2. จุดเด่นเชิงเทคนิคที่ดีขึ้นกว่า v2

* **Isolate BVA ของน้ำหนักได้ดีขึ้น:** TC06–TC09 ตรึง `distance_km` ไว้ที่ `30` (ค่าคงที่ในกลุ่ม 1–50 กม.) ทำให้ไม่ปนกับการเปลี่ยนช่วงระยะทางเหมือน v2


* **เพิ่มความหลากหลายของเทคนิค:** มี `Decision Table` (TC10) แทนที่จะมีแค่ `EP` กับ `BVA`


* **ครอบคลุม `member` ทั้ง 3 ระดับในกลุ่ม EP:** มี `VIP`, `normal`, `none` ครบ



### 3. จุดที่ต้องแก้ก่อนส่ง

* **TC06 (`0.1, 30, normal`):** ควรเป็น `47.5` (`50 × 0.95`) ไม่ใช่ `50
* **TC07 (`1.0, 30, normal`):** ควรเป็น `47.5` (`50 × 0.95`) ไม่ใช่ `50`
* **TC08 (`1.1, 30, normal`):** ควรเป็น `95` (`100 × 0.95`) ไม่ใช่ `100`
* **TC09 (`20.0, 30, normal`):** ควรเป็น `332.5` (`350 × 0.95`) ไม่ใช่ `350`
* **จุดที่ยังขาดอยู่ดี:** ยังไม่มีเคส `> 20` กก. (เช่น `20.1` หรือ `25`) เพื่อทดสอบขอบบนของน้ำหนักแบบ Invalid
