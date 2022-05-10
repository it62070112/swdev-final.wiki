สิ่งที่ต้องทำประกอบไปด้วย
Link ของ GitHub repository สำหรับ code, configuration และเอกสารต่าง ๆ
สำหรับ private repository ให้ทำการ invite user=up1 เข้าไปใน repository ด้วย
ทำการออกแบบและวางแผนการทำงานจากโจทย์ อย่างละเอียด โดยเลือก feature/flow ที่จะทำมาด้วยอย่างน้อย 1 feature/flow เพื่อใช้ในการพัฒนาต่อไป
เขียนในรูปแบบ Markdown เขียนในไฟล์หรือใน Wiki ก็ได้
รูปแบบไม่ได้กำหนด เน้นอธิบายให้เข้าใจและรู้เรื่อง ว่าทำการวางแผนและออกแบบอย่างไร
แนะนำให้อธิบายด้วยภาพและคำบรรยายควบคู่กัน เพื่อช่วยให้เข้าใจได้ง่ายขึ้น ว่ากำลังวางแผน ออกแบบ และคิดอะไร
อธิบายการวางแผนและแตก task งานต่าง ๆ ใน project management tool ที่เลือกใช้
การออกแบบเรื่องของ acceptance test และเรื่องของการทดสอบในแต่ละ level
Code ของ feature ที่ทำอย่างน้อย 1 flow ประกอบไปด้วย
Frontend
Backend
Database
Dockerfile ของแต่ละส่วนการทำงาน
Docker-compose file ของระบบงาน แยกเป็น build กับ deploy
Build => docker-compose-build.yml
Deploy => docker-compose-deploy.yml
Jenkinsfile สำหรับการ build, test, deploy ของระบบงานทั้งหมด
ขั้นตอนประบกอบไปด้วย
Pull code
Unit testing
Component testing
Packaging
Deploy to target server
API/UI testing
โดยการ deploy ให้ทั้ง front/back/database และอื่น ๆ อยู่บนเครื่องเดียวกัน ไม่ต้องแยก
มี Readme file ในรูปแบบ markdown เพื่ออธิบายการออกแบบ วางแผน การ deploy ต่าง ๆ หรือเขียนใน WIKI ก็ได้เช่นกัน
เรื่องของ commit message ก็สำคัญ แนะนำให้เขียน commit message ที่ชัดเจน ระบุถึงสิ่งที่กำลังลงมือทำ จากการวางแผนและออกแบบข้างต้น
ในฝั่งของ Frontend หรือ Backend ให้เก็บค่าและแสดง metric ต่าง ของ feature ที่ทำในข้อสอง และสาม ๆ ดังนี้
จำนวนครั้งการใช้งานของแต่ละ page/api ทั้ง success และ failure 
Response time ในช่วงต่าง ๆ ของแต่ละ page/api ว่าเป็นอย่างไร
โดย metric อยู่ในรูปแบบของ prometheus และแสดง graph ใน grafana
การ build/deploy/run ของทั้ง prometheus และ grafana ให้อยู่ในไฟล์ docker-compose ทั้ง build และ deploy
