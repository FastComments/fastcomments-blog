[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments 이제 전용 Framer 구성 요소 제공[/postlink]

{{#unless isPost}}
FastComments는 이제 Framer Marketplace에서 무료 구성 요소로 제공됩니다. 페이지나 CMS 템플릿에 놓고, 속성 패널에서 Tenant ID를 설정한 뒤 게시하세요. 구성 요소는 댓글 스레드에 맞게 크기가 조정되며, 붙여넣을 코드가 없습니다.
{{/unless}}

{{#isPost}}

### 새로운 기능

FastComments는 이제 Framer 사이트에 댓글을 추가하기 위한 기본 Framer 코드 구성 요소를 제공합니다. 이 구성 요소는 `FastComments`라고 불리며, <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a>에 무료 구성 요소로 등록되어 있습니다. 프로젝트에 추가하고 페이지에 놓은 뒤 속성 패널에서 설정하면 됩니다. 코드는 필요하지 않습니다.

이전에는 Framer 사이트에 FastComments를 설치하려면 HTML 스니펫을 Embed 블록에 붙여넣어야 했습니다. Framer의 Embed 블록은 고정 높이를 가지고 자동으로 크기가 조정되지 않으며, 그래서 이전 가이드에서는 고정 높이인 Streaming Chat 위젯을 권장했습니다. 이제 이 구성 요소는 댓글 스레드에 맞게 크기가 조정됩니다.

### 시작하기

1. <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">FastComments on the Framer Marketplace</a>를 열고 프로젝트에 추가하세요. 구성 요소 URL을 복사하여 캔버스에 붙여넣을 수도 있습니다.
2. 구성 요소를 페이지에 놓거나 CMS 컬렉션 페이지 템플릿에 놓아 각 기사나 CMS 항목마다 자동으로 고유한 스레드가 생성되도록 합니다.
3. 속성 패널에서 **Tenant ID**를 설정합니다. 자신의 Tenant ID는 <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">여기</a>에서 확인할 수 있습니다.
4. 사이트 도메인을 계정에 <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">여기</a>에 추가하세요.
5. 게시합니다.

Framer 편집기의 캔버스에는 정적 플레이스홀더가 표시됩니다. 실시간 위젯은 미리보기와 게시된 사이트에서 실행되므로, 작업 결과를 확인하려면 해당 환경을 확인하세요.

### 속성 패널

모든 설정은 속성 패널에서 할 수 있습니다:

- **Tenant ID**: FastComments 테넌트 ID.
- **Widget**: Comments 또는 Streaming Chat.
- **Thread**: Per Page(페이지 경로 사용) 또는 Custom ID(**Thread ID** 필드 추가).
- **Region**: US 또는 EU. EU를 선택하면 데이터가 EU에 저장됩니다.
- **Dark BG**: 다크 섹션에 대해 위젯을 라이트 텍스트로 전환합니다.
- **Locale**: 예시 `de_de`.

### 얻을 수 있는 것

댓글이 실시간으로 업데이트되며 페이지 새로고침이 필요 없습니다. AI 1차 검열이 스팸 및 악용을 짧은 검토 대기열에 보관합니다. 광고가 없으며, 청중 데이터를 판매하지 않습니다. 요금제는 월 $0.99부터 시작합니다.

### 문서

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">Framer 설치 가이드</a>가 설정 과정을 다룹니다. 구성 요소 소스는 MIT 라이선스로 <a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a>에 공개되어 있습니다.

### 사용해 보기

설치를 진행하기 전에 작동 모습을 확인하고 싶다면, 게시된 Framer 사이트에 있는 <a href="https://sociable-yucca-405238.framer.app/" target="_blank">실제 예시</a>를 확인해 보세요.

### 결론

사이트가 Framer로 구축되었다면, Marketplace에서 구성 요소를 추가하고 Tenant ID를 설정한 뒤 게시하세요. 언제든지 아래에 문제를 남겨주시면 도움을 드리겠습니다.

감사합니다!

{{/isPost}}