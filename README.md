# template-codex-image-workflow

Codex에서 짧은 이미지 요청을 제작용 프롬프트로 확장하고, 검증·이미지 생성·파일 저장까지 한 번에 처리하는 템플릿 저장소입니다.

핵심 워크플로우는 `.agents/skills/image-prompt` 스킬에 들어 있습니다. 요청을 카테고리와 스타일에 맞게 컴파일한 뒤 프롬프트 검증기를 통과시키고, `$imagegen`으로 이미지를 생성합니다.

```text
사용자 요청
  → prompts/<name>.txt
  → $imagegen
  → images/<name>.png
```

## 사용 예시

```text
$image-prompt 투캅스 포스터, 2026년 느낌으로
```

생성된 프롬프트와 이미지는 같은 basename으로 각각 `prompts/`와 `images/`에 저장됩니다. 기존 파일이 있으면 `-v2`, `-v3`처럼 새 버전을 만들어 덮어쓰지 않습니다.

## 주요 구성

- `.agents/skills/image-prompt/`: 프롬프트 컴파일 규칙, 카테고리별 레퍼런스, 검증기
- `prompts/`: 검증된 최종 프롬프트
- `images/`: 해당 프롬프트로 생성한 이미지
