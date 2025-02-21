| ⚙️ Web BE |
| --- |
| <img src="https://github.com/uuuo3o.png" width="100"/> |
| [김진](https://github.com/uuuo3o) |
| **2025.02.10.** 작성 |

## 📖 Redis pub/sub을 이용해서 소켓끼리 데이터 공유하기

### 왜 Redis pub/sub을 사용해야 했을까?

우리 그룹의 목표는 다음과 같았다.

- 가상 캔버스(공용 캔버스 1개 및 그림을 그리는 플레이어 별 캔버스 n개)를 생성해 서버 쪽에도 클라이언트와 동일한 그림을 그림
    - 그림을 그리는 건 drawing gateway에 이미 있으므로 해당 데이터를 서버 쪽도 수신해 가상 캔버스에 그리기로 함
- 가상 캔버스 이미지를 base64 형태로 변환해 OCR 실행
    - 이 작업은 매 라운드마다 실행되어야 하므로 game gateway에서 수행하도록 함

⇒ 이 목표를 수행하기 위해서는 GAME 소켓과 DRAWING 소켓 간 데이터 전달이 필요하다.

socket 통신을 하고 있었기 때문에, namespace 간 데이터 공유가 가능한지 확인하기 위해 소켓 생성 코드를 확인해보았다.

```tsx
/**
 * 네임스페이스별 소켓 생성 함수들입니다.
 * @constant
 */
export const socketCreators: {
  [K in SocketNamespace]: SocketCreator<NamespaceSocketMap[K]>;
} = {
  [SocketNamespace.GAME]: () => createSocket<GameSocket>(SocketNamespace.GAME),
  [SocketNamespace.DRAWING]: (auth) => createSocket<DrawingSocket>(SocketNamespace.DRAWING, auth),
  [SocketNamespace.CHAT]: (auth) => createSocket<ChatSocket>(SocketNamespace.CHAT, auth),
};

const createSocket = <T extends SocketType>(namespace: SocketNamespace, auth?: SocketAuth): T => {
  const options = auth ? { ...SOCKET_CONFIG.BASE_OPTIONS, auth } : SOCKET_CONFIG.BASE_OPTIONS;
  return io(`${SOCKET_CONFIG.URL}${SOCKET_CONFIG.PATHS[namespace]}`, options) as T;
};
```

현재 프로젝트에서는 위 코드로 소켓을 생성 중이다. GAME 소켓은 auth 없이 생성되며, DRAWING과 CHAT 소켓은 auth 옵션을 전달하여 생성하고 있다.

- [[socket.io 문서](https://socket.io/docs/v4/namespaces/)](https://socket.io/docs/v4/namespaces/)에 따르면 동일한 URL과 옵션을 사용하면 하나의 WebSocket 연결이 생성된다고 나와있다.
    - auth 옵션이 같으면 DRAWING과 CHAT 소켓은 서로 같은 WebSocket 연결을 유지하므로 namespace 간 공유가 가능하고(multiplexing), GAME 소켓은 다른 WebSocket 연결을 생성한다.

⇒ 따라서 DRAWING 소켓과 GAME 소켓 간 데이터 전달을 하려면 namespace 간 공유가 아닌 다른 방법을 사용했어야 했다.

그 중에서도 간단하게 구현이 가능한 Redis pub/sub을 활용하기로 했다.

### 어디서 이 작업이 필요할까?

현재 우리 서버에서 생성되는 소켓은 다음과 같은 작업을 한다.

- **`Drawing 소켓`** 한 게임방의 모든 플레이어가 같은 캔버스 화면으로 그림을 그릴 수 함
- **`Game 소켓`** 가상 캔버스에 동일한 그림을 그리고, 해당 캔버스 이미지를 활용해 패널티를 적용해야 함

데이터를 공유해야 하는 이유는 다음과 같다.

- Drawing 소켓에서 사용 중인 CRDT Message가 Game 소켓에서 **가상 캔버스에 그림을 그릴 때 필요**
- Game 소켓에서 OCR 동작 및 선 지우기를 통해 완성된 이미지를 클라이언트에게 전달해야 함
    - 게임 방에 참여한 플레이어에게 동일한 캔버스 이미지를 보여주는 작업을 이미 Drawing 소켓에서 하고 있기 때문

### 전체 코드

```tsx
@Injectable()
export class RedisService {
  private readonly redis: Redis;
  private publisher: Redis;
  private subscriber: Redis;

  constructor(private configService: ConfigService) {
    const redisConfig = {
      host: this.configService.get<string>('REDIS_HOST'),
      port: parseInt(this.configService.get<string>('REDIS_PORT'), 10),
    };

    this.redis = new Redis(redisConfig);
    this.publisher = new Redis(redisConfig);
    this.subscriber = new Redis(redisConfig);
  }

  // ...

  async publish(channel: string, message: string) {
    await this.publisher.publish(channel, message);
  }

  async subscribe(channel: string, callback: (message: string) => void) {
    await this.subscriber.subscribe(channel);
    this.subscriber.on('message', (ch, message) => {
      if (ch === channel) {
        callback(message);
      }
    });
  }

  async unsubscribe(channel: string) {
    await this.subscriber.unsubscribe(channel);
  }
  
  async psubscribe(pattern: string, callback: (channel: string, message: string) => void) {
    await this.subscriber.psubscribe(pattern);
    this.subscriber.on('pmessage', (pattern, channel, message) => {
      callback(channel, message);
    });
  }

  async punsubscribe(pattern: string) {
    await this.subscriber.punsubscribe(pattern);
  }
}
```

위 코드처럼 publish, subscribe 할 수 있게 만들었다.

- 패턴 형식으로도 구독할 수 있다.

```tsx
// drawing.gateway.ts 일부
@SubscribeMessage('draw')
async handleDraw(@ConnectedSocket() client: Socket, @MessageBody() data: { drawingData: any }) {
  const roomId = client.data.roomId;
  if (!roomId) throw new BadRequestException('Room ID is required');

  client.to(roomId).emit('drawUpdated', {
    playerId: client.data.playerId,
    drawingData: data.drawingData,
  });

  await this.redisService.publish(
    `drawing:${roomId}`,
    JSON.stringify({
      playerId: client.data.playerId,
      drawingData: data.drawingData,
    }),
  );
}

// game.gateway.ts 일부
await this.redisService.subscribe(`drawing:${roomId}`, (message) => {
  const { drawingData } = JSON.parse(message);
  // 가상 캔버스에 똑같이 그리기
  this.canvasService.applyDrawing(roomId, drawingData);
});

```

drawing.gateway 코드에서 게임 방 단위로 그림을 publish하고, game.gateway 코드에서 해당 채널을 구독해 가상캔버스에 그림을 그린다.

- 게임 방마다 다른 채널을 생성해서 발행 및 구독할 수 있다. 게임 방마다, 또 매 라운드마다 새로운 가상 캔버스를 생성해 우리가 필요한 이미지를 그려낼 수 있다.

```tsx
// game.gateway.ts 일부
// drawing 시간이 종료되면, 가상 캔버스에 그린 그림을 base64로 변환
const canvasImages = await this.canvasService.getImagesByBase64(roomId);

for (const [playerId, imageBase64] of Object.entries(canvasImages)) {
  const ocrResult = await this.clovaOcr.doOCR(imageBase64);

  // OCR 결과에서 텍스트 영역의 좌표 추출
  const boundaries =
    ocrResult.images[0].fields.map((field) => ({
      playerId,
      boundary: [
        {x: field.boundingPoly.vertices[0].x, y: field.boundingPoly.vertices[0].y},
        {x: field.boundingPoly.vertices[1].x, y: field.boundingPoly.vertices[1].y},
        {x: field.boundingPoly.vertices[2].x, y: field.boundingPoly.vertices[2].y},
        {x: field.boundingPoly.vertices[3].x, y: field.boundingPoly.vertices[3].y},
      ],
    })) || [];
}
```

drawing 시간이 종료되면, 가상 캔버스에 그린 그림을 base64로 변환한다.

base64로 변환한 이미지로 Clova OCR을 수행한다.

- OCR 결과에서 인식한 텍스트 영역의 좌표를 추출한다.

```tsx
// game.gateway.ts 일부
if (boundaries.length > 0) {
  // 텍스트가 있는 영역의 선 지우기
  const eraseMessage = this.canvasService.getEraseLineMessage(roomId, boundaries);
  await this.redisService.publish(
    `erasing:${roomId}`,
    JSON.stringify({
      playerId,
      drawingData: eraseMessage,
    }),
  );
}

// drawing.gateway.ts 일부
async afterInit() {
  await this.redisService.psubscribe('erasing:*', (channel, message) => {
    const roomId = channel.split(':')[1];
    const { playerId, drawingData } = JSON.parse(message);

    this.server.to(roomId).emit('drawUpdated', {
      playerId,
      drawingData,
      isFinalUpdate: true,
    });
  });
}
```

OCR 결과를 활용해 텍스트가 존재하는 영역 내부의 선을 제거한 후 publish한다.

- **`CRDTSyncMessage`** 인 eraseMessage를 publish해 클라이언트 화면에 보일 수 있도록 업데이트한다.

drawing.gateway에서는 이를 subscribe해서 클라이언트 화면에 업데이트한다.

### 🔗 참고 사이트