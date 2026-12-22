# Claude Code용 BİLSEM 작업 안내

먼저 `HANDOFF.md`와 `AGENTS.md`를 읽는다. 이 폴더는 Codex와 공유하는 GitHub 저장소 작업 폴더다. 사용자의 요청을 받으면 최신 `main`을 확인하고 기존 변경을 보존한다. 변경 범위에 맞게 코드를 작성하거나 읽기 전용 검토를 제공한다. 다른 AI가 같은 파일을 편집 중이면 동시에 편집하지 않는다.

Codex가 독립 검토를 요청할 때에는 `--setting-sources project --tools Read --no-session-persistence` 옵션을 사용한다.

완료 전에 해당 기능, 두 언어, 프로필별 동작, 저장과 동기화, 아이패드 화면을 확인한다. 배포 권한이 확인된 경우에만 `main`에 반영하고 공개 사이트에서 동작을 확인한다. 권한이나 자동 승인 검토가 차단하면 우회하지 않는다. Codex의 GitHub 연결 권한이 Claude Code CLI에도 자동으로 전달되는 것은 아니다.
