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
- 삭제됨 작성중