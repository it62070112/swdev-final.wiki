สิ่งที่ต้องทำประกอบไปด้วย <br>
1. Link ของ GitHub repository สำหรับ code, configuration และเอกสารต่าง ๆ <br>
----a. สำหรับ private repository ให้ทำการ invite user=up1 เข้าไปใน repository ด้วย <br>
2. ทำการออกแบบและวางแผนการทำงานจากโจทย์ อย่างละเอียด โดยเลือก feature/flow ที่จะทำมาด้วยอย่างน้อย 1 feature/flow เพื่อใช้ในการพัฒนาต่อไป <br>
----a. เขียนในรูปแบบ Markdown เขียนในไฟล์หรือใน Wiki ก็ได้ <br>
----b. รูปแบบไม่ได้กำหนด เน้นอธิบายให้เข้าใจและรู้เรื่อง ว่าทำการวางแผนและออกแบบอย่างไร <br>
----c. แนะนำให้อธิบายด้วยภาพและคำบรรยายควบคู่กัน เพื่อช่วยให้เข้าใจได้ง่ายขึ้น ว่ากำลังวางแผน ออกแบบ และคิดอะไร <br>
----d. อธิบายการวางแผนและแตก task งานต่าง ๆ ใน project management tool ที่เลือกใช้ <br>
----e. การออกแบบเรื่องของ acceptance test และเรื่องของการทดสอบในแต่ละ level <br>
3. Code ของ feature ที่ทำอย่างน้อย 1 flow ประกอบไปด้วย <br>
----a. Frontend <br>
----b. Backend <br>
----c. Database <br>
----d. Dockerfile ของแต่ละส่วนการทำงาน <br>
----e. Docker-compose file ของระบบงาน แยกเป็น build กับ deploy <br>
--------e1. Build => docker-compose-build.yml <br>
--------e2. Deploy => docker-compose-deploy.yml <br>
----f. Jenkinsfile สำหรับการ build, test, deploy ของระบบงานทั้งหมด <br>
--------f1. ขั้นตอนประกอบไปด้วย <br>
------------f1.1. Pull code <br>
------------f1.2. Unit testing <br>
------------f1.3. Component testing <br>
------------f1.4. Packaging <br>
------------f1.5. Deploy to target server <br>
------------f1.6. API/UI testing <br>
--------f2. โดยการ deploy ให้ทั้ง front/back/database และอื่น ๆ อยู่บนเครื่องเดียวกัน ไม่ต้องแยก <br>
----g. มี Readme file ในรูปแบบ markdown เพื่ออธิบายการออกแบบ วางแผน การ deploy ต่าง ๆ หรือเขียนใน WIKI ก็ได้เช่นกัน <br>
----h. เรื่องของ commit message ก็สำคัญ แนะนำให้เขียน commit message ที่ชัดเจน ระบุถึงสิ่งที่กำลังลงมือทำ จากการวางแผนและออกแบบข้างต้น <br>
4. ในฝั่งของ Frontend หรือ Backend ให้เก็บค่าและแสดง metric ต่าง ๆ ของ feature ที่ทำในข้อที่ 2 และ 3 ดังนี้ <br>
----a. จำนวนครั้งการใช้งานของแต่ละ page/api ทั้ง success และ failure  <br>
----b. Response time ในช่วงต่าง ๆ ของแต่ละ page/api ว่าเป็นอย่างไร <br>
----c. โดย metric อยู่ในรูปแบบของ prometheus และแสดง graph ใน grafana <br>
----d. การ build/deploy/run ของทั้ง prometheus และ grafana ให้อยู่ในไฟล์ docker-compose ทั้ง build และ deploy <br>
5. ในการ run ต่าง ๆ ต้องเขียนอธิบายใน readme file หรือ wiki อย่างละเอียด ซึ่งจะทำการ run ตามที่ได้เขียนมา ซึ่งจะตรวจผลตามนั้น เช่น <br>
----a. ขั้นตอนการ build และ deploy <br>
----b. ข้อตอนการทดสอบหรือเข้าใช้งาน ผ่าน url อะไร อย่างไร <br>
--------b1. เช่นถ้าทดสอบผ่าน API ควรที่จะมี url หรือ postman collection มาให้ เพื่อช่วยการทดสอบง่ายยิ่งขึ้น <br>
6. ในทุก ๆ ข้อจะมีคะแนนเท่ากัน <br>


ข้อสอบ Final <br>
 <br>
โจทย์ที่ 1 การจองวัคซีนเข็มที่ 4 ผ่าน Mobile operator <br>
 <br>
[1] AIS https://www.ais.th/vaccinesforthais/ <br>
[2] TRUE https://vaccine.trueid.net/ <br>
[3] DTAC https://app.dtac.co.th/vaccine/index.html <br>
 <br>
โจทย์ที่ 2 ระบบรับสมัครนักศึกษา <br>
[4] https://new.reg.kmitl.ac.th/admission/#/undergraduate/explore <br>
[5] https://new.reg.kmitl.ac.th/admission/#/master/explore <br>
[6] https://new.reg.kmitl.ac.th/admission/#/phd/explore <br>
[form สำหรับการส่ง](https://docs.google.com/forms/d/e/1FAIpQLSc2WryVcrkIha5QhUUfuVU0pFDsZMNRX_x13EyBPm1wQmNRww/viewform)