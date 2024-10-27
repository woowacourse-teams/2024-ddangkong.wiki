# 📈 땅콩 성능 개선기

### ❌ 개선 전

페이지 | Performance | FCP | LCP | TBT | CLS | Speed Index
-- | -- | -- | -- | -- | -- | --
메인 화면 | 60 | 1.5s | 4.3s | 1,360ms | 0.011 | 1.9s
닉네임 설정 화면 | 70 | 1.5s | 3.3s | 990ms | 0.01 | 1.8s
대기 화면 | 66 | 1.5s | 3.6s | 1,230ms | 0.011 | 1.9s
게임 화면 | 67 | 1.5s | 3.4s | 1,170ms | 0.01 | 2.0s
라운드 결과 화면 | 60 | 1.6s | 4.2s | 1,340ms | 0.011 | 2.3s

### ✅ 개선 후

페이지 | Performance | FCP | LCP | TBT | CLS | Speed Index
-- | -- | -- | -- | -- | -- | --
메인 화면 | 88 | 1.7s | 3.6s | 170ms | 0 | 1.7s
닉네임 설정 화면 | 91 | 1.7s | 2.9s | 210ms | 0 | 1.7s
대기 화면 | 80 | 1.7s | 4.5s | 210ms | 0 | 1.7s
게임 화면 | 85 | 2.2s | 3.7s | 170ms | 0 | 2.2s
라운드 결과 화면 | 88 | 2.0s | 3.3s | 190ms | 0.002 | 2.0s

### 🔍 개선 후 production 환경 lighthouse 측정 결과 
| 메인 화면 | 닉네임 설정 화면 | 대기 화면 | 게임 화면 | 라운드 결과 화면 |
| :-: | :-: | :-: | :-: | :-: |
| <img src="https://github.com/user-attachments/assets/2025b5ca-c207-4451-bb7b-c053fe926d04" /> | <img src="https://github.com/user-attachments/assets/09d34cce-7377-4919-8002-38f70e060caa" /> | <img src="https://github.com/user-attachments/assets/f9ecc608-db46-4342-b0d6-488d11a9c277" /> | <img src="https://github.com/user-attachments/assets/9ac2b07f-cdeb-4235-850d-71443c19bc1c" /> | <img src="https://github.com/user-attachments/assets/4274c6c7-ae4c-42f1-886a-b0626c4a7354" /> |





# 목표했던 타겟 환경에서의 동작 확인

>**[ 목표했던 타겟 환경과 디바이스에서 서비스 핵심 기능 동작 확인 ]**
>
>호스트 환경 : 모바일
>
>네트워크 : Slow 4G (150ms)
>
>CPU 스로틀링 :  6x slowdown
>
>cache : 브라우저 캐시 사용 중지


https://github.com/user-attachments/assets/1e83c94e-b4e7-446c-80e4-d3d8fff5d48e


# 성능 리포트

- **초기 로딩 속도**
    - 네트워크로 불러오는 리소스 크기를 줄이기
    - 이미지 포맷 및 크기 조절
    - 폰트 서브셋 최적화
    - 폰트 preload가 초기 로딩 속도를 지연시키는 문제가 발생했지만, 폰트 덜컹거림은 UX에 악영향을 미친다 생각하여 유지함
- **JS 번들 사이즈 최적화**
    - 코드 스플리팅 적용
    - css-in-js는 런타임에 스타일링이 적용되기 때문에 css 파일을 별도로 분리하지 못함
- **렌더링 최적화**
    - 타이머를 구현하는 과정에서 width와 right를 조작하여 애니메이션 적용
    - transform을 활용하여 리플로우 발생시키지 않도록 설정

### 렌더링 최적화

> 렌더링 시간 감소 : 1686ms -> 87ms (94.84% 개선)

**렌더링 개선 전 : reflow, repaint 발생으로 브라우저 렌더링 시간 지연 (1686ms)**

**렌더링 개선 후 : transform 활용하여 reflow 없이 composition 만으로 애니메이션 동작 (87ms)**

| 개선 전 | 개선 후 |
| :-: | :-: |
| <img src="https://github.com/user-attachments/assets/dd786b35-4d28-4209-b9bc-d7eba2628758" /> | <img src="https://github.com/user-attachments/assets/77e71a3d-99ce-4952-af59-5ca4d4fc2065" /> |


## 레이아웃 시프트 개선

### 스피너 개선

**개선 전**

https://github.com/user-attachments/assets/aa3a4670-5d02-41fa-8246-808490f4ca9f

**개선 후**

https://github.com/user-attachments/assets/7ab42ba3-860b-46e9-98d9-7fe141aa64f8

### 매칭 결과 - 매칭된 사람이 아무도 없는 경우

**개선 전**

https://github.com/user-attachments/assets/ab46601c-dd40-449b-a673-e60157d1b5aa

**개선 후**

https://github.com/user-attachments/assets/ad1d0310-2da3-43f3-99ba-fba8063d1bb3

### 매칭 결과에서 퍼센트 숫자가 오르면서 발생하는 레이아웃 시프트 개선

| 개선 전 | 개선 후|
| :-: | :-: |
| <img src="https://github.com/user-attachments/assets/36f6007e-22f0-4812-bf1a-ef51c0bb397e" /> | <img src="https://github.com/user-attachments/assets/64671ff7-d468-4e78-a1ce-dd135466baf9" /> |

# 느낀 점

- 이미지의 확장자를 바꾸는 것 만으로도 데이터의 크기를 절반 이상 낮출 수 있었다.
- 개선 작업 이후에 Lighthouse 지표 중 TBT에서 가장 큰 개선을 보였다.
- font를 CDN 서버에서 불러올 때 preload 옵션을 추가해 네트워크가 느린 환경에서 UI 상에서 폰트가 변경되는 현상을 없애 사용자 편의성을 높였다.
- 서비스의 규모 자체가 크지 않았기 때문에 성능 향상에서 큰 효과를 보지는 못했다.
- 잦은 refaint, reflow는 frame을 느리게 하기 때문에 CSS의 속성을 사용하여 refaint, reflow를 줄이면 성능 향상에 도움이 된다.
- 애니메이션이 있는 기능들은 layout shift가 발생할 가능성이 높다.

