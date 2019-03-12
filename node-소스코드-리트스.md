### node_server.js
이 예제는 간단한 웹서버 프로그램이다. 
Client가 이 웹서버에 접속하면, Client의 IP 주소를 콘솔 창에 표시 해 준다.
이 기능을 위해 다음과 같은 모듈을 사용하기 때문에 미리 모듈을 설치해야 한다.
`var requestIp = require('request-ip');`

설치 방법은 다음과 같다.
`$npm install request-ip --save`

소스 코드에서는 다음과 같이 해 준다.
`console.log(requestIp.getClientIp(request));`
결과는 다음과 같이 표시된다. 내부 IP로 접속한 경우이다.
`::ffff:192.168.0.36`

