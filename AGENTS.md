# nvim-min 작업 지침

vim.pack 기반 Neovim 설정. 시작은 `init.lua`, 모듈은 `lua/`. 모듈 사이 의존은 README "모듈 의존" 표,
키맵과 유지보수 명령은 README 가 원천이다.

## 명령

- 시험: `nvim --headless -u NONE -l tests/<이름>.lua` (`agent_diff`, `format_ranges`, `layout`, `review`),
  설치 스크립트 시험 `sh scripts/test-manage.sh`
- 포맷: `stylua` (`stylua.toml`)
- 설치, 업그레이드: `sh manage.sh install|upgrade` (사용자가 요청할 때만)

## 규칙

- `~/.config/nvim` 은 이 저장소를 가리키는 링크다. 저장소를 고치면 곧 실제 설정이 바뀐다.
- `nvim-pack-lock.json` 은 플러그인 리비전의 유일한 고정점이다. 플러그인을 더하거나 올릴 때만 바꾸고 함께 커밋한다.
- `lua/local.lua` 는 머신별 파일이라 git 이 추적하지 않는다. 만들거나 커밋하지 않는다.
- 모듈 사이 `require` 를 더하거나 빼면 README "모듈 의존" 표를 함께 고친다.

## 커밋

개인 규칙은 `repo-conventions` 스킬을 따른다. 공개 저장소라 제목은 영어 명령형을 쓴다.
