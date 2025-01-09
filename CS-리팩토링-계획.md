### 리팩토링 목표 아키텍처
![image](https://github.com/user-attachments/assets/b5cef4e3-c10c-477c-be7c-1d76bba627c6)

### 목표

**동시 사용자 수 100명, 실패하는 요청이 없는 경우, 쿼리 응답 시간 : 24초 → 1초**

**-> DB 서버 도커로 감싸고, K8S 도입해서 동적으로 관리하기 (DB 서버, 커넥션 관리를 개선하기)**


### 계획

- k8s로 db서버 스케일링
- 서버 분리하기(API, DB-Connector)
    - **API 서버** : API 관리
    - **DB-Connector 서버** : 사용자 db-container 생성,삭제에 관한 요청 관리
- 쿠버네티스를 어떻게 활용할 것인가?
    - 하나의 서버에서 쿠버네티스를 활용
    - NKS 활용
    - Pod 생성 및 삭제
- CD는 어떻게 할지?
    - 서버 각각 분리 배포
    - 한번에 배포하기