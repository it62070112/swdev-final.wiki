# Feature หลัก:
- 1. การยืนยันตัวตน (ผ่านทาง OTP)
- 2. การกรอกข้อมูลต่าง ๆ เพื่อจองการฉีดวัคซีน
- 3. consentient verification

<p><a href="trello.com"><img
    src="https://github.com/Po-Pon/SW-Development-Tool-And-Environments-Group1/blob/main/Tasks/Task2/trello.png?raw=true"
    height="200"
/></a></p>

> Trello

# การยืนยันตัวตน (ผ่านทาง OTP)
## User Flow

![otp-user-flow](https://raw.githubusercontent.com/it62070112/swdev-final/main/images/1.png)

จากรูป User Flow ข้างต้น สามารถแบ่ง 'ขั้นตอนของผู้ใช้ในการการยืนยันตัวตน (ผ่านทาง OTP)' ออกมาได้เป็นทั้งหมด 5 ขั้นตอน ดังนี้

1. ผู้ใช้งานที่ต้องการทำการจองการฉีดวัคซีนกดลิงค์เข้ามาที่ลิงค์ "https://vaccine.trueid.net/"
2. ผู้ใช้งานทำการกรอกเบอร์โทรศัพท์ในค่าย True
3. ผู้ใช้งานทำการปุ่ม "ขอรหัส OTP"
4. ผู้ใช้งานกรอกเลข OTP
5. ผู้ใช้งานกดปุ่ม "เข้าสู่ระบบ"
## UI Flow

![otp-ui-flow](https://raw.githubusercontent.com/it62070112/swdev-final/main/images/2.png)

<span>* จากรูป ไม่สามารถหารูปของช่องกรอกรหัส OTP มาได้เพราะผู้ทดสอบไม่มีเบอร์โทรศัพท์ของ True</span>

จากรูป UI Flow ข้างต้น จะสามารถแบ่งหน้า UI หลักๆที่มีส่วนเกี่ยวข้องโดยตรงกับการยืนยันตัวตน (ผ่านทาง OTP) ได้ออกมาทั้งหมด 2 หน้าต่าง ดังนี้

1. หน้า index หรือหน้า landing-page เป็นหน้าแรกที่ผู้ใช้จะพบหลังกดลิงค์เข้ามา โดยผู้ใช้จะทำการกรอกเบอร์โทรศัพท์ของ True เพื่อรับรหัส OTP ผ่านทางหน้านี้
2. หน้าแสดงช่องให้กรอกรหัส OTP เป็นหน้าที่ผู้ใช้จะทำการกรอกรหัส OTP เพื่อเป็นการยืนยันตัวตนและเข้าสู่ระบบ

## Acceptance Test

![otp-acceptance-test](https://raw.githubusercontent.com/it62070112/swdev-final/main/images/3.png)

## Technical
**frontend**

content

**backend**

content

## flowchart