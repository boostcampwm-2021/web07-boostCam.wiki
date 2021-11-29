# 기본 설정

NestJS는 WebSocket 사용을 설정하기 위해서 [WebSocketAdapter](https://docs.nestjs.kr/websockets/adapter)를 구현하고 사용합니다.

그리고 socket.io를 사용하면 기본적으로 존재하는 IoAdapter를 이용하여 socket.io 서버 설정을 할 수 있습니다.

# 커스텀 설정

socket.io는 WebSocketAdapter를 구현하는 IoAdapter를 이용합니다. 그리고 이것의 기능을 확장하는 방법은 https://docs.nestjs.kr/websockets/adapter#extend-socketio 를 참고합니다. 예제는 RedisAdapter를 이용하여 socket.io를 확장하는 방법입니다.

# 세션 설정

https://socket.io/docs/v4/faq/#usage-with-express-session

socket.io의 middleware는 express와 호환됩니다. 그래서 express app과 socket.io의 세션 설정을 공유할 수 있습니다.

# nestjs와 socket.io session 설정

그래서, 위 두가지를 합쳐서 사용하면 다음과 같이 IoAdapter를 확장하여 사용할 수 있을 것입니다.


```ts
import { IoAdapter } from '@nestjs/platform-socket.io';
import { Server } from 'socket.io';
import { INestApplication } from '@nestjs/common';

export class MessageSessionAdapter extends IoAdapter {
  private sessionMiddleware;

  constructor(app: INestApplication, sessionMiddleware) {
    super(app);
    this.sessionMiddleware = sessionMiddleware;
  }

  createIOServer(port: number, options?: any): any {
    const server: Server = super.createIOServer(port, options);

    server.use((socket, next) => {
      this.sessionMiddleware(socket.request, {}, next);
    });

    return server;
  }
}

```
위와 같이 WebSocketAdapter를 정의합니다. [IoAdapter](https://github.com/nestjs/nest/blob/master/packages/platform-socket.io/adapters/io-adapter.ts) 내에서 WebSocketAdapter의 create 메소드 내에서 createIOServer를 이용하므로, 이를 재정의합니다.
이때 외부에서 주입받은 session 관련 middleware를 전체 global middleware로 사용하도록 설정합니다.

그러면 main.ts의 bootstrap 함수에서 다음과 같이 사용할 수 있습니다.

```ts
async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  const session = createSessionMiddleware();

  // session middleware를 nestjs app에 등록
  app.use(session);
  // 같은 session middleware를 사용하는 IoAdapter를 사용하도록 설정
  app.useWebSocketAdapter(new MessageSessionAdapter(app, session));
  await app.listen(9000);
}
```

이때 createSessionMiddleware는 express-session 모듈을 이용하여 express session 미들웨어를 만들어서 사용합니다.

## 참고 링크

https://github.com/nestjs/nest/issues/445

https://docs.nestjs.kr/websockets/adapter


