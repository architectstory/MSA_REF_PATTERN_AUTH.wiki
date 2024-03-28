---
### Keycloak 설치
---

* 다운로드 [Keycloak 22.0.1](https://www.keycloak.org/archive/downloads-22.0.1.html)    

![image](https://github.com/architectstory/MSA_REF_PATTERN_AUTH/assets/14208568/346bf888-154d-447a-afa8-12a59e5e81ee)

* 압축 해제 C:\Project\CAA\ENV\keycloak-22.0.1

* keycloak 실행   

```  
PS C:\Users\home> cd C:\Project\CAA\ENV\keycloak-22.0.1\bin   
PS C:\Project\CAA\ENV\keycloak-22.0.1\bin> ./kc.bat start-dev   
```   
![image](https://github.com/architectstory/MSA_REF_PATTERN_AUTH/assets/14208568/f3e28b4f-54c8-4049-8d5f-7b747161acf8)

* keycloak 종료

keycloak이 실행된 창에서 "Ctrl + c" 실행   

![image](https://github.com/architectstory/MSA_REF_PATTERN_AUTH/assets/14208568/30eb31c2-639d-4d2a-8b64-acc2ed7e6a53)

---  
###  Keycloak 실행/종료 .bat 파일 만들기    
---

* 실행 .bat 파일 만들기    
 
"keycloak-start.bat" 이름으로 keycloak 시작하는 파일을 만들고, 아래의 스크립트를 "복사 & 붙여 넣기 & 저장"   

```
@echo off
start /b  C:\\Project\\CAA\\ENV\\keycloak-22.0.1\\bin\\kc.bat start-dev
``` 

* 종료 .bat 파일 만들기

"keycloak-stop.bat"  이름으로 keycloak 종료하는 만들고, 아래의 스크립트를 "복사 & 붙여 넣기 & 저장"    

```
@echo off
netstat -nao | findstr 8080
SET /P keycloak-pid=Enter the PID of the last column that appears on the screen and press Enter  :
echo zookeeper-pid is %keycloak-pid%
taskkill /f /pid %keycloak-pid%
echo %keycloak-pid% is killed
```  
종료 스크립트는 keycloak-stop.bat 실행하면 아래와 같이 PID 를 출력한다.   
PID를 입력하고 종료(enter key)하면 된다. 만약, keycloak server가 실행 중이 아니면 PID가 출력 되지 않는다.  

![image](https://github.com/architectstory/MSA_REF_PATTERN_AUTH/assets/14208568/05660432-7958-4007-bfe3-1e690a7a0756)