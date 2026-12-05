---
name: omniroute
description: OmniRoute(셀프호스팅 AI 게이트웨이) 설치·설정·운영 가이드. 여러 LLM 제공자를 하나의 OpenAI 호환 엔드포인트로 묶고 콤보(폴백 체인)로 자동 라우팅할 때, 또는 Claude Code 등 코딩 도구를 OmniRoute로 연결할 때 사용.
---

# OmniRoute 스킬

OmniRoute는 MIT 라이선스의 셀프호스팅 AI 게이트웨이다. 사용자가 가진 각 제공자의 API 키를 등록하면, 하나의 **OpenAI 호환 엔드포인트**로 요청을 받아 제공자별로 라우팅한다. 대시보드에서 라우팅 규칙, 스코프 키, 분석을 관리한다.

> 제공자 수(수십~수백)와 밸런싱 전략 수(13~14개)는 버전마다 다르다. 구체 수치·옵션은 설치한 버전의 README/대시보드를 기준으로 확인한다. 같은 이름의 포크가 많으므로 공식 저장소(`diegosouzapw/OmniRoute`)인지 확인한 뒤 사용한다.

## 설치

```bash
# npm (기본 포트 20128)
npm i -g omniroute
omniroute            # http://localhost:20128

# Docker
docker run -d -p 20128:20128 -v omniroute-data:/app/data diegosouzapw/omniroute
```

## 사용 흐름

1. 대시보드(`http://localhost:20128`)에서 제공자를 연결하고 API 키를 등록한다.
2. **콤보(Combo)** 를 만든다: 제공자/모델을 순서대로 묶은 폴백 체인. 앞 제공자가 실패·한도 초과면 다음으로 넘어간다.
3. 밸런싱 전략 선택: priority, weighted, fill-first, round-robin, P2C, random, least-used, cost-optimized 등.
4. 클라이언트를 `base_url=http://localhost:20128/v1`, 발급한 OmniRoute 키로 설정하고 모델명에 콤보 이름을 쓴다.
5. Claude Code, Codex, Cline 등은 README의 `setup-*` 명령으로 자동 연결할 수 있는지 먼저 확인한다.

## 작업 시 규칙

- 제공자 API 키·OmniRoute 키는 레포에 커밋하지 않는다. 환경변수나 대시보드에만 둔다.
- 외부에 노출(터널, 클라우드 배포)할 때는 반드시 인증 키를 켜고 스코프 키를 쓴다.
- 문서와 실제 동작이 다르면 설치 버전의 README/`--help`를 우선한다.
- 폴백 순서는 비용·품질·한도를 근거로 정하고, 이유를 사용자에게 한 줄로 설명한다.

## 참고

- GitHub: https://github.com/diegosouzapw/OmniRoute
- Docker Hub: https://hub.docker.com/r/diegosouzapw/omniroute
- npm: https://socket.dev/npm/package/omniroute
