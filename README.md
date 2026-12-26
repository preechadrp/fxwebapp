# fxwebapp

เว็บแอป Spring Boot 4 + Thymeleaf (Java 21) ที่เปิดอยู่ใน `WebView` ของ [fxapp](https://github.com/preechadrp/fxapp)
และเรียก method ของ Java ใน fxapp ผ่าน JavaScript (`window.fxBridge`)

สื่อสารได้ 2 ทิศทาง:

- **หน้าเว็บ → fxapp:** กรอกข้อความ (ค่าเริ่มต้น `hello fxapp`) แล้วกดปุ่ม **ส่งไปยัง fx**
  หน้าเว็บจะแสดงตัวหมุนระหว่างรอ fxapp ทำงาน แล้ว fxapp จะแสดง popup ข้อความที่กรอก
- **fxapp → หน้าเว็บ:** ข้อความที่ส่งจากแถบด้านบนของหน้าต่าง fxapp จะแสดงในส่วน
  "fxapp → fxwebapp" พร้อมเวลา โดยข้อความใหม่อยู่บนสุด

## สิ่งที่ต้องมี

| เครื่องมือ | เวอร์ชัน |
|---|---|
| JDK | 21 |
| Maven | 3.9 ขึ้นไป |

## วิธีรัน

```powershell
cd fxwebapp
mvn spring-boot:run
```

เว็บจะรันที่ `http://localhost:8080/`

หรือ build เป็นไฟล์ jar แล้วรัน:

```powershell
mvn package
java -jar target/fxwebapp-1.0.0-SNAPSHOT.jar
```

### Deploy บน server

1. build jar แล้วคัดลอก `target/fxwebapp-1.0.0-SNAPSHOT.jar` ไปไว้ที่ server ที่มี Java 21 ขึ้นไป
2. รัน `java -jar fxwebapp-1.0.0-SNAPSHOT.jar` ค่าเริ่มต้นรับการเชื่อมต่อจากทุก network interface ที่พอร์ต 8080
3. เปิด firewall ของ server ให้เข้าพอร์ต 8080 ได้ เช่นใน Windows (รัน PowerShell แบบ Administrator):

   ```powershell
   New-NetFirewallRule -DisplayName "fxwebapp 8080" -Direction Inbound -Protocol TCP -LocalPort 8080 -Action Allow
   ```

4. ตั้ง `web.url` ใน `fxapp.properties` ที่เครื่อง user ให้ชี้มาที่ server นี้ เช่น `web.url=http://192.168.1.10:8080/`
   (ดู [คู่มือ deploy ของ fxapp](https://github.com/preechadrp/fxapp#คู่มือ-deploy-ให้-user))

### ใช้งานร่วมกับ fxapp

1. รัน fxwebapp ตามขั้นตอนด้านบน
2. เปิด terminal อีกอัน แล้วรัน fxapp (ดูรายละเอียดใน [README ของ fxapp](https://github.com/preechadrp/fxapp))

   ```powershell
   cd fxapp
   mvn compile exec:exec
   ```

3. ในหน้าต่างของ fxapp
   - กดปุ่ม **ส่งไปยัง fx** ในหน้าเว็บ เพื่อส่งข้อความไป fxapp
   - พิมพ์ในช่อง **ข้อความถึงเว็บ** ด้านบนของหน้าต่าง แล้วกด **ส่งไปยังเว็บ** เพื่อส่งข้อความมาแสดงในหน้าเว็บ

ถ้าเปิด `http://localhost:8080/` ในเบราว์เซอร์ปกติ หน้าเว็บจะไม่พบ `window.fxBridge`
และจะแสดงข้อความด้วย `alert()` ของเบราว์เซอร์แทน ใช้ทดสอบหน้าเว็บโดยไม่ต้องเปิด fxapp ได้

### เปลี่ยนพอร์ต

แก้ `server.port` ใน `src/main/resources/application.properties` หรือส่งค่าตอนรัน:

```powershell
mvn spring-boot:run "-Dspring-boot.run.arguments=--server.port=9090"
```

ถ้าเปลี่ยนพอร์ต ต้องบอก fxapp ด้วย: `mvn compile exec:exec "-Dweb.url=http://localhost:9090/"`

## โครงสร้างโค้ด

| ไฟล์ | หน้าที่ |
|---|---|
| `src/main/java/com/example/fxwebapp/FxwebappApplication.java` | จุดเริ่มต้นของ Spring Boot |
| `src/main/java/com/example/fxwebapp/HomeController.java` | หน้า `/` ส่งค่าเริ่มต้น `hello fxapp` ไปให้ template |
| `src/main/resources/templates/index.html` | หน้าจอ ตัวหมุน JavaScript ที่เรียก `window.fxBridge` และฟังก์ชัน `window.receiveFromFx` ที่ fxapp เรียก |
| `src/main/resources/application.properties` | พอร์ต 8080 และปิด cache ของ Thymeleaf |

JavaScript ห่อ callback ของ Java ไว้ใน `Promise`:

```javascript
function sendToFx(text) {
    return new Promise(function (resolve, reject) {
        window.fxBridge.showMessage(text, function (reply, error) {
            if (error) { reject(new Error(error)); } else { resolve(reply); }
        });
    });
}
```

ฟังก์ชันที่ fxapp เรียกเมื่อส่งข้อความมา (fxapp ใช้ `window.call("receiveFromFx", text)`):

```javascript
window.receiveFromFx = function (text) {
    // ใส่ข้อความด้วย textContent (ไม่ใช่ innerHTML) ข้อความจึงแสดงตามที่ส่งมา
    // และไม่ถูกตีความเป็น HTML หรือรันเป็นโค้ด
};
```

หมายเหตุ: Spring Boot 4 ใช้ `spring-boot-starter-webmvc` ซึ่งเป็นชื่อใหม่ของ `spring-boot-starter-web`
