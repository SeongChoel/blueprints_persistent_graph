# blueprints_persistent_graph

**TinkerPop Blueprints** 인터페이스를 따르는 **영속성 그래프(Persistent Graph)** 구현입니다. 인메모리 한계가 있는 TinkerGraph 스타일의 그래프를 **MariaDB**에 저장하여 애플리케이션 재시작 이후에도 데이터를 유지합니다.  
핵심은 **JDBC + SQL**로 Vertex/Edge/Property를 CRUD 하고, Blueprints 호환 API로 다룰 수 있게 한 것입니다.

---

## 프로젝트

- **문제**: 일반적인 TinkerGraph는 **인메모리**라서 프로세스가 종료되면 데이터가 사라집니다.
- **해결**: 내부 저장소를 **MariaDB(디스크 기반)** 로 바꿔 **영속성**을 확보했습니다.  
  JDBC와 직접 SQL을 사용해 그래프 요소(Vertex/Edge/Property)를 RDB 스키마로 매핑하고, 동일한 탐색/조작 경험을 제공하는 것을 목표로 했습니다.

---

## 주요 기능

- **Vertex / Edge / Property CRUD**
  - `addVertex`, `addEdge`, `getVertices`, `getEdges`, `setProperty/getProperty` 등 Blueprints 스타일의 API 제공
- **영속성 보장**
  - MariaDB 테이블 설계로 데이터가 디스크에 저장되어 **재시작 후에도 유지**
- **트랜잭션/일관성**
  - 작업 단위를 트랜잭션으로 묶어 **부분 실패시 롤백** 가능 (JDBC 트랜잭션)
- **대용량 적재를 위한 배치 삽입(선택)**
  - 다량의 Vertex/Edge 적재 시 배치/프리페어드 스테이트먼트 사용
- **간단한 탐색 최적화**
  - 방향성(OUT/IN) 인덱싱 컬럼으로 1~2-hop 탐색 비용 감소

---
## 테스트용 공개 데이터셋

SNAP (Stanford Large Network Dataset) 메시지/이메일 네트워크 등
예: CollegeMsg, EU Email 등으로 Vertex/Edge 적재 후 탐색 성능을 확인합니다.
