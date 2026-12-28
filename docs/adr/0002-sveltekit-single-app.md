# ใช้ SvelteKit เป็นแอปเดียว ไม่แยก API

ระบบสร้างด้วย SvelteKit, Drizzle, PostgreSQL และ daisyUI ใน container เดียว เหมือน as-dashboard ที่ผู้ดูแลคนเดียวกันดูแลอยู่ เพราะเป็นระบบขนาดกลาง (50–500 รายงานต่อเดือน) ที่มีแต่ฟอร์มและตาราง จึงใช้วิธีติดตั้งและ runbook เดิมซ้ำได้ ที่มา: [เทคโนโลยีและสภาพแวดล้อมติดตั้ง](https://github.com/rawinan-soma/envi-ebs/issues/20)

## Considered Options

- **Angular + NestJS** และ **Elysia API + เว็บแยก**: มี API แยกชัดเจน แต่มีสองแอปให้ดูแล และยังไม่มีระบบอื่นที่ต้องเรียก API

## Consequences

- ยังไม่มี API สำหรับระบบภายนอก ถ้าต้องเชื่อมต่อภายหลังต้องเพิ่ม endpoint เอง
