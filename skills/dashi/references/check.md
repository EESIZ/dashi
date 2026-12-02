# 검사 전용

검사만 요청했다면 `route`, `classify`, `sentence_gate`, `check`, `admin_check` 등 필요한 검사·참고 도구만 쓴다.

- 기준 분포를 사용자 글로 갱신하지 않는다.
- 참고 도구를 호출한 것만으로 본문이 승인되는 것은 아니다.
- 작성 경로가 없는 장르는 적용할 수 있는 도구의 범위와 한계를 설명하고 검사한다.
- `lit_methods`(로컬)는 문학 방법 카드를 준다.
- `essay_example`은 예문 원문 말뭉치를 배포하지 않으므로 기본 배포본에서 `reference_not_distributed`를 돌려준다. 수필 작성은 이 원문을 쓰지 않는다.
