# Check EDI Orca

เครื่องมือตรวจสอบเอกสารขาเข้าเรือก่อนจัดทำใบขนสินค้าขาเข้า (Thailand ocean import) —
เทียบ **MANIFEST** (รายงานจากสายเรือ, .xls/.xlsx หรือ PDF "CARGO MANIFEST") กับ **ENTER**
(จดหมายแก้ MANIFEST ของ ORCA FORWARD, .pdf) ทีละ B/L แล้วสร้างรายงาน `EDI.xlsx` แบบไฮไลต์สี
บอกจุดที่ต้องแก้ก่อนยื่นใบขน

> **ข้อจำกัด:** หน้าเว็บรองรับเฉพาะ **ENTER ฟอร์มของ ORCA FORWARD**
> ถ้าเจอฟอร์มของเจ้าอื่นหน้าเว็บจะแจ้งว่าไม่ใช่ฟอร์มของ ORCA FORWARD · ไฟล์ CNTRS ไม่นำมาเทียบ

## ใช้งานบนเว็บ (ไม่ต้องติดตั้ง)

เว็บรวม: https://rattanao.github.io/Check-MNF-Forwarder/ → เมนู **Check EDI Orca**
(เว็บรวมดึงโค้ดจาก repo นี้ให้เองทุกชั่วโมง)

1. ลากไฟล์ **MANIFEST** (.xls/.xlsx หรือ PDF) และ **ENTER ของ ORCA** มาวางพร้อมกัน
   (ORCA ส่ง ENTER มา B/L ละไฟล์ — ใส่พร้อมกันได้ทุกไฟล์ ตั้งชื่ออะไรก็ได้)
2. ใส่ SHED NO. ที่แจ้ง แล้วกด **ตรวจสอบ**
3. ดูผลบนหน้าเว็บ หรือกด **ดาวน์โหลด EDI.xlsx**

ไฟล์ถูกประมวลผลในเบราว์เซอร์ของผู้ใช้เท่านั้น ไม่มีการอัปโหลดไปที่ใด

โค้ดหน้าเว็บอยู่ที่ `docs/` (`index.html` + `core.js` — ฐานเดียวกับ Check EDI Sinotrans ต่างกันที่ตัวอ่าน ENTER)

## ฟอร์ม ENTER ที่รองรับ

หน้าละ 1 B/L:

```
ORCA FORWARD CO.,LTD. (HEAD OFFICE)
TO   : HEUNG A LINE CO.,LTD.                         DATE : NOV 2,2026
FROM : XX                 STATUS : CY/CY
RE   : SAWASDEE XXXX V.2612S
... ARRANGE TO AMEND MANIFEST AS WELL AS DELIVERY ORDER AS FOLLOW:-
B/L NO.: HASLK01260000123      CONTR.  ABCU1234567/20'/GP
                                       (ตู้ที่ 2 พิมพ์ใต้ตู้แรก)
MARKS AND NOS.        NO.OF P'KGS      DESCRIPTION OF GOODS
ABC CO., LTD.         39 PALLETS       PVC FLOORING
                 GROSS WT. = 42,809.000 KGS.
                      CBM. = 39.000
CNEE : ABC IMPORT-EXPORT CO.,LTD.
```

## กฎการตรวจ

- แจ้งผลเฉพาะ B/L ที่มีใน ENTER (B/L อื่นของ MANIFEST ทั้งลำเรือไม่แสดง) · B/L ที่มีใน ENTER แต่ไม่มีใน MANIFEST = วิกฤต
- WOODEN CASE ≠ CASE
- SHED NO. ต้องตรงเลขที่แจ้งทุก B/L (ตรง = `-`) ยกเว้น LAOS = 0124
- STATUS: CY/CY, FCL, ลากตู้ = CY ; LCL, ขน = LCL ; CFS, เปิดตู้ = LCL/CFS
- MARKS / DESC เทียบเข้ม · DG / REEFER / TRANSIT พบฝั่งใดก็เตือน
