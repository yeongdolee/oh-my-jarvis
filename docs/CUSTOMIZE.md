# 커스텀 가이드

설정 파일 `jarvis.yaml` 하나에서 다 바꾼다. 코드 안 건드려도 된다.

## 이름

`name: Jarvis`를 원하는 이름으로 바꾼다. SOUL.md, 깨우는 말, 텔레그램·디스코드 봇 표시 이름, 전화 화면에 뜨는 이름이 같이 바뀐다.

## 두뇌

`brain.provider: hermes`가 기본이다. `openjarvis`로 바꾸면 오픈자비스 두뇌로 바뀐다. 전화·브리핑·울림은 두뇌와 상관없이 같다.

## LLM

`llm.provider: ollama`, `model: qwen3:8b`이 기본이다. Codex로 테스트할 때만 `hermes model`에서 OpenAI Codex를 고른다. API 키도, Codex CLI도 필요 없다. 단, Codex는 유료 구독이고 인터넷이 필요하다.

Claude 구독은 다른 하네스에 안 된다. Claude를 쓰고 싶으면 API 키(종량제)로만 쓴다.

## 목소리

`tts.provider: kokoro`가 기본이다. `edge` / `piper` / `elevenlabs`로 바꿀 수 있다. ElevenLabs는 유료, 무료는 한 달 10분 정도다.

## 음성 답변 이모지

TTS가 이모지 이름이나 특수 기호를 소리 내어 읽을 수 있어 음성 답변은 기본적으로 텍스트만 쓴다. 사용자가 글자로 이모티콘을 명시적으로 요청한 경우만 예외다. 다시 허용하려면 `jarvis.yaml`에서 주석 처리된 `voice.emoji` 설정을 풀고 `true`로 바꾼다.

## STT

`stt.model: medium`이 기본이다. `small` / `large-v3`로 바꿀 수 있다. tiny/base는 IT 용어에 약하다.

## 아침 브리핑

`briefing.time: "07:00"`, `ring: true`가 기본이다. 시간을 바꾸거나, 울리지 않고 문자만 보내게 바꿀 수 있다.

## 전화 규칙

`phone.ring_timeout_seconds: 30`, `max_retries: 2`가 기본이다. 방해금지 시간대는 `phone.quiet_hours`에서 바꾼다.

## VPN

`vpn.provider: headscale`이 기본이다. `tailscale` / `netbird` / `wireguard` / `lan`으로 바꿀 수 있다.

## 채널

`messaging.telegram: off`, `messaging.discord: off`가 기본이다. 켜면 텔레그램은 밖에서 문자 질문용, 디스코드는 집에서 음성 채널 대화용이다. 둘 다 꺼도 전화는 된다.

## 용어집

`glossary.yaml.example`을 복사해서 `glossary.yaml`로 저장한다. 자기 분야 용어를 넣으면 STT 교정에 쓴다.
