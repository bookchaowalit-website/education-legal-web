# 01 — Business process (As-Is / To-Be)

education-legal-web คือหน้า "ฐานความรู้กฎหมาย" แบบ client-only ที่แสดงหัวข้อแนะนำ 5 รายการซึ่งเขียนเองในโค้ด ให้ผู้เยี่ยมชมค้นหา กรองตามกลุ่มหัวข้อ และเปิดอ่านความหมายและคำถามถัดไป เป็นเพียงการปูพื้นทั่วไป ไม่ใช่คำปรึกษากฎหมาย ไม่มี API หรือที่เก็บข้อมูล

Last reviewed: 2026-11-28 · commit `82d10e5`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  OWNER["owner แก้ lib/legal.ts (5 รายการ)"] --> MAIN["push main + CI"]
  MAIN --> DEPLOY["Vercel deploy [ต้องยืนยัน: PRODUCT.md ว่า CLI, ไม่มี Git link]"]
  VISITOR["ผู้เยี่ยมชม เปิด /"] --> VIEW["entries-view: รายการจาก lib/legal.ts"]
  VIEW --> SEARCH["ค้นหา title/meaning/family (ไม่สนตัวพิมพ์, ตัดช่องว่าง)"]
  VIEW --> FILTER["กรองกลุ่ม: all, contracts, process, privacy, creative work, business"]
  SEARCH --> PICK["รายการที่เปิดอยู่ถูกซ่อน = เปิดรายการแรกที่เห็น"]
  FILTER --> PICK
  PICK -->|"ไม่มีรายการตรง"| NONE["แจ้งว่าไม่มีรายการเปิดอยู่"]
  PICK --> DETAIL["แสดง meaning, document touchpoint, next question + ข้อความ: general orientation, not legal advice"]
  VISITOR --> MORE["/more-projects : redirect ถาวรไป bookchaowalit.com"]
  VIEW -->|"error ฝั่ง browser"| SENTRY["Sentry (errors only, scrub PII) ถ้ามี DSN"]
```

Sources: `lib/legal.ts`, `components/entries-view.tsx`, `app/page.tsx`, `lib/sentry.ts`, `next.config.ts`, `PRODUCT.md`

หมายเหตุจากโค้ด: ไม่มี API route ไม่มี storage; การส่งข้อมูลออกนอกเบราว์เซอร์มีเพียง error report ไป Sentry เมื่อมี DSN; สถานะ deploy ตรวจจากโค้ดไม่ได้ [ต้องยืนยัน]

## To-Be (`PRODUCT.md` §Live URL and deploy state)

```mermaid
flowchart LR
  OWNER["owner แก้ lib/legal.ts"] --> MAIN["push main + CI"]
  MAIN --> DEPLOY["Vercel Git deploy จาก repo นี้ (push = deploy)"]
  DEPLOY --> SITE["legal.bookchaowalit.com รุ่นล่าสุด"]
```

Sources: `PRODUCT.md` (owner action D9: connect Vercel Git to this repository)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | Vercel project ไม่มี Git link, deploy ด้วย CLI (ณ 2026-10-23) → เชื่อม Vercel Git กับ repo นี้ | decide | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9) [ต้องยืนยัน: สถานะปัจจุบัน] |

## Open questions

- Vercel project `bookchaowalit-legal-frontend` มี Git link แล้วหรือยัง
