| ⚙️ Web BE |
| --- |
| <img src="https://github.com/uuuo3o.png" width="100"/> |
| [김진](https://github.com/uuuo3o) |
| **2025.01.22.** 작성 |


## 📖 Redis List 삽입 방식 변경

### Redis 자료구조, List

> [#](https://redis.io/docs/latest/develop/data-types/lists/) Redis lists are linked lists of string values. Redis lists are frequently used to:
> 
> - Implement stacks and queues.
> - Build queue management for background worker systems.
- Redis List는 string 값의 연결 리스트이다.
    - **`LPUSH/RPUSH`** 각각 리스트의 head, tail에 새로운 요소를 추가
    - **`LPOP/RPOP`** 각각 리스트의 head, tail의 요소를 제거하고 반환
    - **`LLEN`** 리스트의 길이 반환
    - **`LMOVE`** 한 리스트의 요소를 다른 리스트로 이동
    - **`LRANGE`** 리스트에서 특정 범위의 요소를 반환
    - **`LTRIM`** 리스트를 특정 범위의 요소로 줄임

> **Performance**
> 
> 
> List operations that access its head or tail are O(1), which means they're highly efficient. However, commands that manipulate elements within a list are usually O(n). Examples of these include **[LINDEX](https://redis.io/docs/latest/commands/lindex/)**, **[LINSERT](https://redis.io/docs/latest/commands/linsert/)**, and **[LSET](https://redis.io/docs/latest/commands/lset/)**. Exercise caution when running these commands, mainly when operating on large lists.
> 
- List의 head, tail 작업의 시간 복잡도는 O(1)임을 알 수 있다.

### 기존 코드를 어떻게 바꿀 수 있을까?

```tsx
async addPlayerToRoom(roomId: string, playerId: string, player: Player) {
  const multi = this.redisService.multi();
  multi.lpush(`room:${roomId}:players`, playerId);
  multi.hset(`room:${roomId}:players:${playerId}`, player);
  await multi.exec();
}
```

기존 코드는 유저를 추가하기 위해 **`LPUSH`** 를 사용하는 것으로 확인할 수 있다. 나는 **`LPUSH`** 대신에 **`RPUSH`** 를 사용해보려고 한다.

“어차피 시간 복잡도는 O(1)로 동일한데 왜 삽입 방식을 변경하려고 하지?” 싶을 수 있겠지만.. 아래 **`joinRoom`** 메서드 내부를 변경해보고 싶었기 때문이다.

```tsx
// game.service.ts 코드의 일부
async joinRoom(roomId: string) {
  const [room, roomSettings, players] = await Promise.all([
    this.gameRepository.getRoom(roomId),
    this.gameRepository.getRoomSettings(roomId),
    // getRoomPlayers 메서드로 Redis List 내 정보를 모두 가져옴
    this.gameRepository.getRoomPlayers(roomId),
  ]);

  // 에러 처리 부분

  const playerId = v4();
  const nickname = this.generateNickname();
  const player: Player = {
    // 플레이어 정보 저장
  };

  const isFirstPlayer = players.length === 0;
  if (isFirstPlayer) {
    room.hostId = playerId;
    await this.gameRepository.updateRoom(roomId, { hostId: playerId });
  }

  await this.gameRepository.addPlayerToRoom(roomId, playerId, player);

  const updatedPlayers = [player, ...players].reverse();

  return { room, roomSettings, player, players: updatedPlayers };
}
```

이 코드에서 가장 신경 쓰이는 부분이 바로 **`updatedPlayers`** 를 저장하는 부분이다.

addPlayerToRoom 메서드에서 **`LPUSH`** 로 플레이어 정보를 저장하기 때문에 가장 마지막에 참여한 플레이어가 head에 저장된다. 게임 방에 가장 마지막으로 참여한 사람 순서대로 저장되고 있는 것이다.

해당 부분을 게임 방에 참여한 순서로 정렬하기 위해서 **`reverse()`** 를 사용하는 것으로 보인다.

이 부분을 고치기 위해 **Redis List에 삽입 방식을 변경하는 것**이다.

**`LPUSH`** 가 아닌 **`RPUSH`** 로 List에 삽입한다면 게임 방에 참여한 순서로 저장이 가능하다. 이렇게 저장한다면, getRoomPlayers 메서드로 가져온 players 배열도 참여한 순서대로 값이 들어있을 것이고, 아래 코드도 다음과 같이 변경이 가능하다.

```tsx
// 기존 코드
const updatedPlayers = [player, ...players].reverse();

// 변경된 코드
const updatedPlayers = [...players, player];
```

이렇게 하면 스프레드 문법때문에 시간 복잡도는 O(n)으로 동일하겠지만, 실제 연산 횟수는 **`2n`** 에서 **`n`** 으로 거의 절반 정도로 줄어들게 된다.

### 코드를 변경해보자!

먼저 기존 코드( **`LPUSH`** + **`reverse()`** )를 실행해보자. 확실하게 확인하기 위해서 updatedPlayers 배열을 콘솔에 출력해보았다.

1️⃣첫 번째 유저 접속

![image](https://github.com/user-attachments/assets/ecdfc54b-3d57-4c0d-a8bb-e08872c7bf6b)

![image](https://github.com/user-attachments/assets/7b718d18-ce5a-470c-90f9-fdd47730d55a)

2️⃣ 두 번째 유저 접속

![image](https://github.com/user-attachments/assets/06a4741a-a973-4b88-8186-73035795fb81)

![image](https://github.com/user-attachments/assets/744bd07c-2c5a-4cf1-b5c9-15c11b57699d)

여기서부터 확인할 수 있듯이, Redis List에는 가장 나중에 들어온 순으로, 실제 코드에서는 가장 먼저 들어온 순으로 정렬해서 사용하고 있다.

3️⃣ 세 번째 유저 접속

![image](https://github.com/user-attachments/assets/289a3d8f-6f45-4ac1-b5ea-69baf098e067)

![image](https://github.com/user-attachments/assets/ba8536ae-3113-441a-9c40-e60d0abcb4c3)

마지막에 참여한 사람이 가장 위에 삽입되고 있어서 이를 해결하기 위해 **`reverse()`** 를 사용하고 있다는 것이 확실해졌다.

그럼 다음과 같이 코드를 수정해보자.

```tsx
// game.repository.ts 코드의 일부
async addPlayerToRoom(roomId: string, playerId: string, player: Player) {
    const multi = this.redisService.multi();
    // multi.lpush(`room:${roomId}:players`, playerId);
    multi.rpush(`room:${roomId}:players`, playerId);
    multi.hset(`room:${roomId}:players:${playerId}`, player);
    await multi.exec();
}

// game.service.ts 코드의 일부
async joinRoom(roomId: string) {
  const [room, roomSettings, players] = await Promise.all([
    this.gameRepository.getRoom(roomId),
    this.gameRepository.getRoomSettings(roomId),
    // getRoomPlayers 메서드로 Redis List 내 정보를 모두 가져옴
    this.gameRepository.getRoomPlayers(roomId),
  ]);

  // 에러 처리 부분

  const playerId = v4();
  const nickname = this.generateNickname();
  const player: Player = {
    // 플레이어 정보 저장
  };

  const isFirstPlayer = players.length === 0;
  if (isFirstPlayer) {
    room.hostId = playerId;
    await this.gameRepository.updateRoom(roomId, { hostId: playerId });
  }

  await this.gameRepository.addPlayerToRoom(roomId, playerId, player);

  // const updatedPlayers = [player, ...players].reverse();
  const updatedPlayers = [...players, player];
  return { room, roomSettings, player, players: updatedPlayers };
}
```

![image](https://github.com/user-attachments/assets/e8c1d06c-be94-44fe-8c01-3253cf132aa2)

![image](https://github.com/user-attachments/assets/5d422c05-911f-4d1a-9db4-059606ad3dc2)

이제는 따로 **`reverse()`** 하지 않아도 게임방에 참여한 순서대로 관리할 수 있게 되었다!

추가로 게임 방을 나갈 때, 호스트 유저가 나가게 된다면, 호스트 바로 다음에 들어온 플레이어로 호스트를 변경해주는 로직이 있다.

```tsx
async leaveRoom(roomId: string, playerId: string) {
  // ...

  let hostId = room.hostId;
  if (hostId === playerId) {
    hostId = remainingPlayers[remainingPlayers.length - 1].playerId;
    await this.gameRepository.updateRoom(roomId, { hostId });
  }
  
  // ...
}
```

이 부분도 이제 마지막에 위치한 플레이어가 아닌 가장 앞에 위치한 플레이어로 변경할 수 있게 수정했다.

```tsx
  if (hostId === playerId) {
    hostId = remainingPlayers[0].playerId;
    await this.gameRepository.updateRoom(roomId, { hostId });
  }
```

### 🔗 참고 사이트

[Redis lists](https://redis.io/docs/latest/develop/data-types/lists/)

[Redis 2 - Redis의 자료구조 및 명령어 [ List편 ]](https://tjdans.tistory.com/16)