# Polyfoam Smart Delivery

ระบบจัดการงานขนส่งและติดตามรถบรรทุกแบบเรียลไทม์ (Delivery & Fleet Management)
พัฒนาเพื่อใช้งานจริงในฝ่ายขนส่งของโรงงาน ตั้งแต่รับออเดอร์ วางเส้นทาง มอบหมายคนขับ ติดตาม GPS ไปจนถึงงานซ่อมบำรุงและความปลอดภัย

> **หมายเหตุ:** repo นี้เป็น showcase สำหรับแสดงผลงานเท่านั้น ซอร์สโค้ดจริงเก็บเป็น private repository
> เพราะเป็นระบบที่ใช้งานในบริษัทและมีข้อมูลคนขับ ลูกค้า และตำแหน่งรถจริง จึงไม่เปิดเผยโค้ดและข้อมูลใด ๆ ของระบบ

<p align="center"><img src="images/hero.jpg" alt="Polyfoam Smart Delivery" width="560"></p>

## ฟีเจอร์หลัก

**งานขนส่ง**
- จัดการออเดอร์และการจัดส่ง พร้อมเช็กลิสต์ก่อนออกรถ
- วางแผนเส้นทาง คำนวณระยะทาง และดูประวัติเส้นทางย้อนหลัง
- แผนที่ติดตามรถแบบเรียลไทม์ (Leaflet) เชื่อมต่อ GPS tracking API พร้อมจุดสนใจ (POI)

**รถและคนขับ**
- ทะเบียนรถ (Fleet) ระยะทางรายวัน บันทึกการเติมน้ำมันและอัตราสิ้นเปลือง
- งานซ่อมบำรุงตามรอบ / แจ้งซ่อม
- ข้อมูลคนขับ การมอบหมายงาน ประวัติ และพฤติกรรมการขับขี่

**ความปลอดภัยและการแจ้งเตือน**
- ปุ่ม SOS รายงานอุบัติเหตุ และรายชื่อติดต่อฉุกเฉิน
- ระบบแจ้งเตือน (Notifications) และ Audit Log

**รายงาน**
- Dashboard และรายงานสรุป พร้อมกราฟ (Recharts) และ export Excel

## Tech Stack

| ส่วน | เทคโนโลยี |
| --- | --- |
| Framework | Next.js (App Router), React 19, TypeScript |
| UI | Tailwind CSS 4, lucide-react, Recharts |
| แผนที่ | Leaflet, react-leaflet, polyline decoding |
| Database | Prisma ORM, Microsoft SQL Server |
| Integration | GPS tracking API (ตำแหน่งรถ, ระยะทาง, เหตุการณ์อุปกรณ์) |
| Deploy | Windows hosting (IIS) |

## โครงสร้างหน้าหลัก

`Dashboard` · `Map` · `Orders` · `Route plan / distance / history` · `Trucks` · `Fleet: vehicles / fuel / maintenance` ·
`Drivers: assign / history / behavior` · `Safety: SOS / accident / contacts` · `Reports` · `Notifications` · `Settings`

---

## English

**Polyfoam Smart Delivery** is a delivery and fleet management web app used in production by a manufacturing plant's logistics team:
orders, route planning, live GPS truck tracking on a map, driver assignment and behaviour, fleet fuel and maintenance records,
safety (SOS, accident reports) and reporting dashboards.

Stack: Next.js App Router, React 19, TypeScript, Tailwind CSS, Prisma, SQL Server, Leaflet.

This repository is a **showcase only**. The source code is private because the system handles real driver, customer and vehicle-location data.

Developed by **Parichat** · [GitHub profile](https://github.com/Parichat65154)
