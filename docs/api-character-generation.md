# 캐릭터 생성 API 명세서 (→ 정본으로 이동)

> **이 문서의 정본은 스튜디오 루트 `../docs/api/character-generation-api.md` 다**
> (mong-studio 작업 공간 기준 `docs/api/character-generation-api.md`).
>
> 두 벌이 각자 갱신되며 갈라졌던 것을 2026-07-09 정본으로 병합했다 — 이 사본에만 있던
> presigned PUT `headers` 함정(403 SignatureDoesNotMatch), `STORAGE_NOT_CONFIGURED`(503),
> `appearance_payload` 매핑은 모두 정본에 반영됨. cancel/quota 엔드포인트도 정본에만 있다.
>
> **여기에 내용을 다시 추가하지 말 것.** 계약이 바뀌면 정본을 고치고,
> 구현 코드는 `apps/characters/{urls,views,serializers,tasks}.py` 를 본다.
