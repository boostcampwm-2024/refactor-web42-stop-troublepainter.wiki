## 개요

- OCR로 텍스트가 인식된 영역을 얻을 수 있다.
- point-in-polygon으로 영역 안에 선을 제거하자.

## 네이버 클로바 OCR 응답 형식

네이버 클로바 OCR을 통해 텍스트가 인식된 사각형 영역을 얻을 수 있다. 

```json
[
  {
    "x": 159,
    "y": 81
  },
  {
    "x": 384,
    "y": 77
  },
  {
    "x": 386,
    "y": 211
  },
  {
    "x": 161,
    "y": 214
  }
]
```

이 게임에서 캔버스 위에 그려지는 선들은 CRDT 데이터로 이루어져 있고, CRDT 데이터에서 선은 두 점으로 이루어져 있다. 이제 선의 두 점이 모두 텍스트가 인식된 영역 안에 존재한다면 선이 그 안에 있다고 판단하고, 삭제하도록 하자.

## 점이 사각형 안에 있는지 판별하기

점이 사각형 안에 있는지 어떻게 알 수 있을까? 

CCW를 이용하여 볼록 다각형 내부에 점이 존재하는지 판별할 수 있다. 용어를 정리하면 아래와 같다.

- `CCW(Counter Clock Wise)` : 세 점의 방향을 판단하는 알고리즘
    - 반시계 방향이면 양수(+)
    - 시계 방향이면 음수(-)
    - 일직선이면 0
- `볼록 다각형` : 모든 내각이 **180° 이하인 다각형**

이 알고리즘의 순서는 다음과 같다.

1. 다각형의 꼭짓점을 시계 또는 반시계 방향으로 정렬한다.
2. 판별하려는 점과 다각형의 꼭짓점과 인접한 꼭짓점으로 CCW를 구한다.
3. 모든 다각형의 꼭짓점에 대해 2번을 반복한다.
4. 시계 방향과 반시계 방향이 동시에 나오지 않았다면 점은 다각형 내부에 있다.   

이미지로 보면 아래와 같다.

![https://velog.io/@vkdldjvkdnj/boj09875](https://github.com/user-attachments/assets/ee962825-3b29-4bef-b79c-d325fe673ee2)

이를 코드로 작성하면 아래와 같다.

```
const isPointInBoundary = (point: { x: number; y: number }, boundary: { x: number; y: number }[]) => {
  const C = point;
  const crossList = boundary.map((A, index) => {
    const B = boundary[(index + 1) % boundary.length];
    return (B.x - A.x) * (C.y - A.y) - (B.y - A.y) * (C.x - A.x); //CCW 
  });
  return crossList.every((cross) => cross >= 0) || crossList.every((cross) => cross <= 0);
};
```

## 선을 삭제하기

이제 선의 두 점이 모두 사각형 안에 있으면 선을 삭제하면 된다.

아래의 `resultMapState`은 아이디와 삭제할 스트로크가 key-value로 된 map이다. 이 데이터를 클라이언트들에게 보내면 CRDT 알고리즘에 의해 선이 삭제된다.

```jsx
const resultMapState = lwwMap
  .getActiveStrokes() // 활성화된 선을 배열로 반환
  .filter(({ stroke, id }) =>
    newBoundaryList.some(({ boundary, playerId }) => {
      if (playerId !== lwwMapState[id].peerId && playerId !== this.SHARED_PLAYER_ID) return false;
      // 선의 점이 모두 경계 안에 있는지 확인
      return stroke.points.every((strokePoint) => isPointInBoundary(strokePoint, boundary));
    }),
  )
  .reduce((acc: MapState, { id, stroke }) => { // crdt 형식으로 데이터 재구성
    acc[id] = { peerId: lwwMapState[id].peerId, timestamp: stroke.timestamp, value: stroke, isDeactivated: true };
    return acc;
  }, {});
```