# Temporary Field
### ลักษณะ
Parameter หรือ ตัวแปร หรือ Field ต่างๆ ใน Class อาจจะไม่ถูกใช้งาน หรือไม่มีประโยชน์
หรือถูกใช้งานแบบชั่วคราว

### สาเหตุ
ส่วนใหญ่จะเกิดขึ้นในการสร้าง Algorithm ที่ต้องการ Input จำนวนมาก ดังนั้น แทนที่จะสร้าง Parameter จำนวนมากใน Method กลับตัดสินใจสร้าง Field สำหรับข้อมูลนี้ใน Class ซึ่ง Field เหล่านี้จะถูกใช้เฉพาะใน Algorithm หรือเมื่อต้องการเท่านั้น และไม่ได้ใช้ในเวลาอื่นอีกเลย ทำให้บางครั้งเราคาดหวังว่าจะได้ข้อมูลจากการดึงข้อมูลของ Field นั้น แต่กลับไม่ได้อะไรเลย

### การแก้ไข
Temporary Field และ Code ทั้งหมดที่ทำงานบน Field เหล่านี้สามารถไปนำแยกเป็น Extract Class ได้ ซึ่งก็คือการสร้าง Method Object เพื่อให้ได้ Result เหมือนกับการแทนที่ Method ด้วย Method Object และอีกวิธีคือการเพิ่มเงื่อนไขหรือตรวจสอบ Null Object ใน Code

### ตัวอย่าง Code แบบง่าย
* Temporary Field

        int sum (a, b) {
            int total = a + b;
            return total;
        }

* Solution

        int sum (a, b) {
            return a + b;
        }

