# 폰툰 프로젝트와 Git 레포와의 관계

## Git 레포

- 폰툰에서 번역할 원본 모드와 번역된 한글 모드가 저장되는 곳입니다.
- Git 레포의 폴더 구조는 다음과 같습니다
- Git 레포 (예시)
    - More-events-mod
        - en
        - ko
    - Gigastructural-Engineering-More
        - en
        - ko
    - Aggressive-Crisis-Engine
        - en
        - ko
    - 등등

## 폰툰 프로젝트
- 폰툰에서 번역을 하기 위해서 프로젝트를 만들게 되는데, 이때 Git 레포의 주소와 모드 폴더를 지정할 수 있습니다.
- 프로젝트 생성 시 `Download prefix or path to TOML file` 항목을 채워넣지 않으면 Git 레포 내의 모든 모드가 프로젝트에 추가됩니다

## 예시

### Git 레포 구조
![Git 레포 구조](https://user-images.githubusercontent.com/18366634/126027375-b4e07f63-03f9-4ddc-b4f3-71bad8aec2ae.png)

### 프로젝트
![프로젝트](https://user-images.githubusercontent.com/18366634/126027326-570dff67-3eaa-4b41-bb96-74da36d4eda0.png)

### 폰툰
![폰툰 프로젝트](https://user-images.githubusercontent.com/18366634/126027380-e6d24509-c28a-4396-be87-280e79bcab2d.png)
