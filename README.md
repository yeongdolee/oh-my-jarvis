# oh-my-jarvis (OMJ)

전화처럼 쓸 수 있는 개인 비서 자비스 템플릿. 윈도우 노트북 + 안드로이드 폰, 완전 무료 오픈소스 기본값.

- 두뇌: Hermes Agent (기본) / OpenJarvis (선택)
- CLI: `omj`
- 폰 앱: [oh-my-jarvis-phone](https://github.com/yeongdolee/oh-my-jarvis-phone) (별도 레포, OMJ Phone)

## 5분 시작

```powershell
# Windows (PowerShell)
irm https://raw.githubusercontent.com/yeongdolee/oh-my-jarvis/main/scripts/install.ps1 | iex
omj setup
omj doctor
```

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/yeongdolee/oh-my-jarvis/main/scripts/install.sh | sh
omj setup
omj doctor
```

## 세 가지 통화

1. 아침 전화 — 아침 7시에 자비스가 먼저 전화처럼 울리고, 받으면 아침 브리핑을 말로 해준다.
2. 사용자가 거는 전화 — "헤이 자비스"로 부르거나, 홈 버튼을 길게 누르거나, 앱을 열어서 말한다.
3. 자비스가 거는 전화 — 정해둔 조건일 때만 건다. 아침 브리핑, 급한 메일, 긴 작업 완료.

## 설정은 파일 하나

`jarvis.yaml` 하나에서 다 바꾼다. 이름, 깨우는 말, 목소리, 언어, 브리핑 시간, 전화 규칙, VPN, 채널, 모델, 용어집.

```yaml
brain:
  provider: hermes   # hermes / openjarvis
name: Jarvis
wake_word: "hey jarvis"
```

자세한 건 `docs/CUSTOMIZE.md`를 봐라.

## 구조

```
oh-my-jarvis/
  README.md
  jarvis.yaml            # 설정 파일 하나. 여기가 전부다.
  .env.example           # 키 자리만. 진짜 키는 절대 안 넣는다.
  hermes/profiles/jarvis/
    SOUL.md              # 정체. 이름 바꾸면 여기가 바뀐다.
    config.yaml.example
    cron/                # 아침 브리핑, 긴급 알림 규칙
    skills/              # 전화, 브리핑, 용어집 교정 등
  brains/
    hermes/              # 헤르메스용 어댑터
    openjarvis/          # 오픈자비스용 어댑터 (울림 다리)
  scripts/
    install.ps1
    install.sh
    backup.sh
    migrate-vpn.sh
  docs/
    CUSTOMIZE.md
    TROUBLESHOOTING.md
```

폰 앱은 별도 레포 `oh-my-jarvis-phone`에 있다. 이 레포에는 폰 앱 릴리스 링크만 건다.

## 비용

기본값은 전부 0원이다. Hermes MIT, Ollama 로컬, faster-whisper, Kokoro / Edge TTS, WakeHermesClaw 포크, Headscale.

유료가 되는 지점: ElevenLabs(무료 한 달 10분), Tailscale 회사용, Codex/Claude API. 이 템플릿에서는 셋 다 안 쓴다. 쓰고 싶은 사람만 자기 키를 넣어서 쓴다.

## 라이선스

MIT. 자세한 건 `LICENSE`을 봐라.
