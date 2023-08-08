# Requirements
- Java 17
- Node.js 16 or higher
- MariaDB
- SSL

# Setup
## Database
[application.properties](https://github.com/5tarlight/Jasao/blob/4587144453c493ffdd47743019eebe4cf354a493/jasao-server/src/main/resources/application.properties#L3-L4)를 참조해 DB에 유저를 설정합니다. 공개된 credential을 사용하지 않는 것이 좋습니다.

## SSL
1. SSL 서비스를 통해 인증서를 발급받습니다.
2. 인증서를 아래 명령어를 통해 `.p12`파일로 변환합니다.
```bash
openssl pkcs12 -export -out keystore.p12 -inkey private.key -in certificate.crt
```
또는 다른 `key-tool`등을 사용해도 됩니다. 입력한 비밀번호를 기억해야 합니다.

3. `keystore.p12`파일을 백엔드의 `resources`폴더로 옮기고 [application.properties](https://github.com/5tarlight/Jasao/blob/4587144453c493ffdd47743019eebe4cf354a493/jasao-server/src/main/resources/application.properties#L9-L11)을 적절히 수정합니다.

4. 프론트엔드의 `ssl` 폴더에 `crt`파일과 `key`파일을 넣습니다.
5. `package.json`의 `start`등의 명령에 인증서를 연결합니다.
```json
"scripts": {
  "start": "BROWSER=none HTTPS=true SSL_CRT_FILE='./ssl/certificate.crt' SSL_KEY_FILE='./ssl/private.key' react-scripts start",
  "start:http": "react-scripts start",
  "build": "react-scripts build",
  "test": "react-scripts test",
  "eject": "react-scripts eject"
},
```

## Cors
[`SecurityConfig.kt`파일](https://github.com/5tarlight/Jasao/blob/4587144453c493ffdd47743019eebe4cf354a493/jasao-server/src/main/kotlin/io/yeahx4/jasao/SecurityConfig.kt#L59-L66)을 적절히 수정합니다.
