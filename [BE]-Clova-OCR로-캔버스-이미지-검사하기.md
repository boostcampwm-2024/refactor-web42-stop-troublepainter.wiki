| ⚙️ Web BE |
| --- |
| <img src="https://github.com/uuuo3o.png" width="100"/> |
| [김진](https://github.com/uuuo3o) |
| **2025.02.04.** 작성 |

## 📖 Clova OCR

### 🍀 Clova OCR 이란?

이미지(사진) 속 글자 위치를 찾고 어떤 글자인지 자동으로 알아내는 광학 문자 인식 기술을 제공하는 네이버 클라우드 플랫폼의 서비스

### 🪧 Clova OCR - 데모로 실행해보기

NCloud Clova OCR은 번거롭게 API 연동을 하지 않아도 데모로 실행할 수 있는 기능이 있다. 지원하는 확장자와 용량에 맞게 파일을 업로드하면 테스트해볼 수 있다.


![image](https://github.com/user-attachments/assets/c8993b01-5aad-4dce-837b-dfc688b8a828)


또, 데모와 API 호출 수를 합산해 월 100회 무료 제공하고 있다. 다음 알림과 같이 실행할 때마다 몇 회 사용했는지도 알려주고 있어서 테스트 용도로는 부담 없이 사용 가능하다.

![image](https://github.com/user-attachments/assets/eeb7903c-f0ed-462f-91d0-cef22531731e)

(100회 초과 시 General OCR 일반 글자 추출 서비스 기준으로 건당 3원이라는 요금이 발생한다.)

간단하게 그림판으로 이미지를 만들어 OCR을 실행해보았다.

![image](https://github.com/user-attachments/assets/3991d976-65f1-4877-8d2f-abd9a44f09c5)

우측 상단에 **`다운로드`** 버튼을 누르면 실제 API 응답값과 동일한 JSON 파일을 다운로드 받을 수 있다.

다운로드 받은 JSON 파일은 다음과 같다.

```json
{"version":"V2","requestId":"ba6c36ddbfd446ecb91eeed9b7875504","timestamp":1738567068688,"images":[{"uid":"c0150da739b944ce97b91d25d090a43f","name":"demo","inferResult":"SUCCESS","message":"SUCCESS","validationResult":{"result":"NO_REQUESTED"},"convertedImageInfo":{"width":1152,"height":648,"pageIndex":0,"longImage":false},"fields":[{"valueType":"ALL","boundingPoly":{"vertices":[{"x":159.0,"y":81.0},{"x":384.0,"y":77.0},{"x":386.0,"y":211.0},{"x":161.0,"y":214.0}]},"inferText":"토끼","inferConfidence":1.0,"type":"NORMAL","lineBreak":true},{"valueType":"ALL","boundingPoly":{"vertices":[{"x":710.0,"y":143.0},{"x":989.0,"y":156.0},{"x":982.0,"y":299.0},{"x":704.0,"y":286.0}]},"inferText":"당농","inferConfidence":0.9278,"type":"NORMAL","lineBreak":true},{"valueType":"ALL","boundingPoly":{"vertices":[{"x":235.0,"y":254.0},{"x":570.0,"y":246.0},{"x":574.0,"y":398.0},{"x":239.0,"y":406.0}]},"inferText":"Rabbit","inferConfidence":0.9979,"type":"NORMAL","lineBreak":true},{"valueType":"ALL","boundingPoly":{"vertices":[{"x":432.0,"y":431.0},{"x":886.0,"y":461.0},{"x":875.0,"y":633.0},{"x":421.0,"y":603.0}]},"inferText":"깡촌깡총","inferConfidence":0.7362,"type":"NORMAL","lineBreak":true}]}],"originalFileName":"토끼","imageType":"png"}
```

(JSON 파일을 읽기 쉽게 fomatter를 사용했다.)

```json
{
  "version": "V2",
  "requestId": "ba6c36ddbfd446ecb91eeed9b7875504",
  "timestamp": 1738567068688,
  "images": [
    {
      "uid": "c0150da739b944ce97b91d25d090a43f",
      "name": "demo",
      "inferResult": "SUCCESS",
      "message": "SUCCESS",
      "validationResult": {
        "result": "NO_REQUESTED"
      },
      "convertedImageInfo": {
        "width": 1152,
        "height": 648,
        "pageIndex": 0,
        "longImage": false
      },
      "fields": [
        {
          "valueType": "ALL",
          "boundingPoly": {
            "vertices": [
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
          },
          "inferText": "토끼",
          "inferConfidence": 1,
          "type": "NORMAL",
          "lineBreak": true
        },
        {
          "valueType": "ALL",
          "boundingPoly": {
            "vertices": [
              {
                "x": 710,
                "y": 143
              },
              {
                "x": 989,
                "y": 156
              },
              {
                "x": 982,
                "y": 299
              },
              {
                "x": 704,
                "y": 286
              }
            ]
          },
          "inferText": "당농",
          "inferConfidence": 0.9278,
          "type": "NORMAL",
          "lineBreak": true
        },
        {
          "valueType": "ALL",
          "boundingPoly": {
            "vertices": [
              {
                "x": 235,
                "y": 254
              },
              {
                "x": 570,
                "y": 246
              },
              {
                "x": 574,
                "y": 398
              },
              {
                "x": 239,
                "y": 406
              }
            ]
          },
          "inferText": "Rabbit",
          "inferConfidence": 0.9979,
          "type": "NORMAL",
          "lineBreak": true
        },
        {
          "valueType": "ALL",
          "boundingPoly": {
            "vertices": [
              {
                "x": 432,
                "y": 431
              },
              {
                "x": 886,
                "y": 461
              },
              {
                "x": 875,
                "y": 633
              },
              {
                "x": 421,
                "y": 603
              }
            ]
          },
          "inferText": "깡촌깡총",
          "inferConfidence": 0.7362,
          "type": "NORMAL",
          "lineBreak": true
        }
      ]
    }
  ],
  "originalFileName": "토끼",
  "imageType": "png"
}
```

**`fields`** 에서 인식된 개별 텍스트에 대한 정보를 확인할 수 있다.

- 주요 필드
    - **`inferText`** 인식된 텍스트
    - **`inferConfidence`** 인식된 텍스트의 신뢰도; 0 ~ 1로 값이 클 수록 정확도가 높음.
    - **`boundingPoly - vertices`** 각각 Bouding Poly X, Y축 좌표 값

(주요 필드 이외의 정보가 궁금하다면 [NCloud API 가이드 - General OCR](https://api.ncloud-docs.com/docs/ai-application-service-ocr-ocr#%EC%9D%91%EB%8B%B5-%EB%B0%94%EB%94%94)에서 확인 가능하다.)

위 주요 필드를 통해서 제시어와 연상 단어인지 여부를 판단해 패널티를 부여하는 방식으로 진행할 수 있다!

> **`inferText`** 필드를 통해 제시어와 연상 단어인지 확인해보기
**`boudingPoly - vertices`** 필드의 X, Y축 좌표 값을 통해 글자를 가리기(해당 영역 모자이크 또는 검정색 사각형 생성)
> 

## 📖 Clova OCR로 캔버스 이미지 검사하기

### 📷 어떤 방식으로 캔버스 이미지를 전달받을 수 있을까?

처음에는 NCloud의 Object Storage 서비스를 이용해 캔버스 사진을 업로드 및 다운로드 한 후 Clova OCR API를 이용하려고 했다.

그러나, 직접적인 구현이나 공부 전에 canvas api에서 바로 base64 이미지로 만들 수 있는지 궁금해져서 빠르게 Claude에게 질문해보았다!

![image](https://github.com/user-attachments/assets/d0ee742b-8178-432c-b23e-028be7a04446)

우리가 사용 중인 Canvas API와 skai-canvas 모두 변환 방법을 제공하고, 그룹원분들께 질문했을 때 이미지를 따로 저장할 필요성이 없다고 하셔서 바로 해당 아이디어를 공유해드렸다!

현재(2025.02.04.) 우리 그룹의 목표 상 skia-canvas로 그린 캔버스 이미지만 base64로 동작하면 되므로, [skia-canvas 공식 문서 중 toDataURL 부분](https://skia-canvas.org/api/canvas#todataurl)을 확인해보았다.

> **`toDataURL(format, {page, format, matte, density, msaa, quality, outline, colorType})` returns → `Promise<String>`**
> 
> 
> **This method accepts the same arguments and behaves similarly to [.toBuffer()](https://skia-canvas.org/api/canvas#tobuffer). However instead of returning a Buffer, it returns a string of the form `"data:<mime-type>;base64,<image-data>"` which can be used as a `src` attribute in `<img>` tags, embedded into CSS, etc.**
> 

toDataURL() 메서드를 이용해, Clova OCR API에서 사용할 수 있는 base64 형태로 변환할 수 있다. (물론, 앞에 prefix 부분은 제거해야 한다.)

### ⌨️ 전체 코드

```tsx
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import axios, { AxiosInstance } from 'axios';
import * as crypto from 'crypto';

@Injectable()
export class ClovaOcr {
  private readonly client: AxiosInstance;

  constructor(private configService: ConfigService) {
    const secretKey = this.configService.get<string>('CLOVA_OCR_SECRET_KEY');
    const invokeUrl = this.configService.get<string>('CLOVA_OCR_INVOKE_URL');

    this.client = axios.create({
      baseURL: invokeUrl,
      headers: {
        'Content-Type': 'application/json',
        'X-OCR-SECRET': secretKey,
      },
    });
  }

  async doOCR(base64Data: string): Promise<string[]> {
    // data:<image/png>;base64, 와 같은 prefix 제거
    const data = base64Data.split(',')[1];

    const requestData = {
      images: [
        {
          format: 'png',
          name: crypto.randomUUID(),
          data,
        },
      ],
      requestId: crypto.randomUUID(),
      version: 'V2',
      timestamp: Date.now(),
    };

    const response = await this.client.post('', requestData);
    return response.data;
  }
}
```

Clova OCR API에서 원하는 요청값으로 보내고, 응답값을 받는 코드이다.

아직 응답값은 **`response.data`** 전체로 반환 중이지만, 이후에 해당 값을 정제해주기만 하면 되니 기본적인 틀은 이렇게 잡으면 될 것이다!

### 🔗 참고 사이트
[General OCR](https://api.ncloud-docs.com/docs/ai-application-service-ocr-ocr)

[[OCR/AI] 네이버 클로바(Clova) OCR 모델 API 신청부터 직접 사용해보기(feat.코랩)](https://sooeun67.github.io/data%20science/ocr-naver-clova/)

[Canvas | Skia Canvas](https://skia-canvas.org/api/canvas#todataurl)