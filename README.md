# Choi Skills Hub

워녁이의 AI Skills를 위한 스킬 모음입니다.


<table>
<tr>
<td valign="top">

### [Skills](#skills)

- [Deploy on AWS](#deploy-on-aws)
- [GSAP Skills](#gsap-skills)
- [Graphify](#graphify)
- [Figma Skills](#figma-skills)

</td>
<td valign="top">

### [MCP](#mcp)

- [CodeGraph](#codegraph)
- [Grafana](#grafana)
- [Atlassian Rovo](#atlassian-rovo)
- [Blockscout MCP](#blockscout-mcp)
- [Excalidraw](#excalidraw)
- [Context7](#context7)
- [draw.io](#drawio)

</td>
</tr>
</table>

---

# Skills


## [Deploy on AWS](https://github.com/awslabs/agent-plugins/tree/main/plugins/deploy-on-aws)

설치 명령어:
```
/plugin marketplace add awslabs/agent-plugins
/plugin install deploy-on-aws@agent-plugins-for-aws
```

애플리케이션 소스를 분석해 적합한 AWS 서비스를 추천하고, IaC(CDK/CloudFormation)를 생성하며, 비용을 추정하고 아키텍처 다이어그램까지 만들어주는 플러그인. "deploy to AWS", "AWS 아키텍처", "estimate AWS cost" 등에서 트리거.

| 스킬 이름 | 한줄 설명 |
| --- | --- |
| Deploy | 소스 분석 → AWS 서비스 추천 → CDK/CloudFormation IaC 생성 → 비용 추정 |
| AWS Architecture Diagram | 공식 AWS4 아이콘·단계별 범례·다크모드를 갖춘 draw.io 아키텍처 다이어그램 생성 |

연동 MCP 서버:

| 서버 이름 | 한줄 설명 |
| --- | --- |
| awsiac | IaC 베스트 프랙티스·정립된 패턴 가이드 |
| awsknowledge | 아키텍처 추천 및 AWS 서비스 가이드 |
| awspricing | 비용 추정을 위한 실시간 AWS 요금 정보 |

> 요구사항: Python 3.9+, `defusedxml`, AWS CLI(유효한 자격증명). 다이어그램 export는 draw.io 데스크톱 설치 시 사용 가능(선택).

---

## [GSAP Skills](https://github.com/greensock/gsap-skills)

설치 명령어: `npx skills add https://github.com/greensock/gsap-skills`


| 스킬 이름 | 한줄 설명 |
| --- | --- |
| gsap-core | 코어 API — `gsap.to()`, `from()`, `fromTo()`, easing, duration, stagger, `matchMedia()` |
| gsap-timeline | 타임라인 — `gsap.timeline()`, position 파라미터, 중첩, 재생 제어로 애니메이션 시퀀싱 |
| gsap-scrolltrigger | ScrollTrigger — 스크롤 연동 애니메이션, 핀 고정, scrub, 트리거, 패럴랙스 |
| gsap-plugins | GSAP 플러그인 — ScrollTo, ScrollSmoother, Flip, Draggable, SplitText, SVG·물리 플러그인 등록·사용 |
| gsap-react | React/Next.js — `useGSAP` 훅, refs, `gsap.context()`, 언마운트 클린업 |
| gsap-frameworks | Vue·Svelte 등 비React 프레임워크 — 라이프사이클, 스코핑, 언마운트 클린업 |
| gsap-performance | 퍼포먼스 — transform 우선, 레이아웃 스래싱 회피, will-change, 배칭으로 60fps 유지 |
| gsap-utils | `gsap.utils` — clamp, mapRange, normalize, interpolate, random, snap, toArray, wrap, pipe |

---

## [Graphify](https://github.com/Graphify-Labs/graphify)

설치 명령어: `uv tool install graphifyy && graphify install`


| 스킬 이름 | 한줄 설명 |
| --- | --- |
| graphify query | `graphify query "<질문>"` — 범위 한정 서브그래프 검색 |
| graphify path | `graphify path A B` — 두 개념 간 최단 경로 추적 |
| graphify explain | `graphify explain "<엔티티>"` — 개념 상세 탐색 |

---

## Figma Skills

설치 명령어: `/plugin install figma@claude-plugins-official`


| 스킬 이름 | 한줄 설명 |
| --- | --- |
| figma-use | `use_figma` 호출 전 반드시 로드해야 하는 필수 선행 스킬 (쓰기/JS 실행 컨텍스트) |
| figma-use-figjam | FigJam 컨텍스트에서 `use_figma` 사용을 돕는 보조 스킬 |
| figma-implement-design | Figma 디자인을 1:1 비주얼 충실도의 프로덕션 코드로 변환 |
| figma-generate-design | 앱 페이지/뷰/멀티섹션 레이아웃을 Figma로 작성·갱신 |
| figma-generate-library | 코드베이스로부터 Figma에 디자인 시스템(토큰·컴포넌트·테마) 구축·정합 |
| figma-code-connect | Figma 컴포넌트와 코드 스니펫을 매핑하는 Code Connect 템플릿 생성·유지 |
| figma-create-design-system-rules | 프로젝트별 Figma-to-Code 규칙 생성 |
| figma-create-new-file | 새 Figma/FigJam 빈 파일 생성 |
| figma-generate-diagram | `generate_diagram` 호출 전 로드하는 다이어그램 타입 라우팅 스킬 |

#### References:
- [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)
- [Figma skills for MCP (Help Center)](https://help.figma.com/hc/en-us/articles/39166810751895-Figma-skills-for-MCP)
- [Figma Community — Skills](https://www.figma.com/community/skills)

---

# MCP

## [CodeGraph](https://github.com/colbymchenry/codegraph)

설치 명령어: `npm install -g @colbymchenry/codegraph && codegraph install`

Claude code 추가:
```
claude mcp add --scope project \
  codegraph -- codegraph serve --mcp
```

```
{
  "mcpServers": {
    "codegraph": {
      "type": "stdio",
      "command": "codegraph",
      "args": [
        "serve",
        "--mcp"
      ]
    }
  }
}
```
프로젝트마다 `codegraph init`으로 초기화


## [Grafana](https://github.com/grafana/mcp-grafana)

설치 명령어: `uvx mcp-grafana`

Claude code 추가:
```
claude mcp add --scope project \
  --env GRAFANA_URL=http://localhost:3000 \
  --env GRAFANA_SERVICE_ACCOUNT_TOKEN=glsa_@@@@ \
  grafana -- uvx mcp-grafana
```

```
{
  "mcpServers": {
    "grafana": {
      "command": "uvx",
      "args": [
        "mcp-grafana"
      ],
      "env": {
        "GRAFANA_URL": "http://localhost:3000",
        "GRAFANA_SERVICE_ACCOUNT_TOKEN": "glsa_@@@@"
      }
    }
  }
}
```
`GRAFANA_URL`과 서비스 계정 토큰(`GRAFANA_SERVICE_ACCOUNT_TOKEN`)을 본인 환경에 맞게 설정


## [Atlassian Rovo](https://www.atlassian.com/platform/remote-mcp-server)

설치 명령어: `npx -y mcp-remote@latest https://mcp.atlassian.com/v1/mcp/authv2`

Claude code 추가:
```
claude mcp add --scope project \
  --env ATLASSIAN_SITE_URL=https://WORKSPACE.atlassian.net/ \
  --env ATLASSIAN_USER_EMAIL=whchoi@WORKSPACE.com \
  atlassian-rovo-mcp -- npx -y mcp-remote@latest https://mcp.atlassian.com/v1/mcp/authv2
```

```
{
  "mcpServers": {
    "atlassian-rovo-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote@latest",
        "https://mcp.atlassian.com/v1/mcp/authv2"
      ],
      "env": {
        "ATLASSIAN_SITE_URL": "https://WORKSPACE.atlassian.net/",
        "ATLASSIAN_USER_EMAIL": "whchoi@WORKSPACE.com"
      }
    }
  }
}
```
`ATLASSIAN_SITE_URL`과 `ATLASSIAN_USER_EMAIL`을 본인 워크스페이스에 맞게 설정 (첫 실행 시 OAuth 인증)


## [Blockscout MCP](https://github.com/imelon2/blockscout-mcp-server)

설치 명령어: `npx -y blockscout-mcp-server`

Claude code 추가:
```
claude mcp add --scope project \
  --env CHAINS_FILE=./chains.json \
  --env ONLY_CHAINS_FILE=true \
  blockscout -- npx -y blockscout-mcp-server
```

```
{
  "mcpServers": {
    "blockscout": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "blockscout-mcp-server"
      ],
      "env": {
        "CHAINS_FILE": "./chains.json",
        "ONLY_CHAINS_FILE": "true"
      }
    }
  }
}
```
`CHAINS_FILE`이 가리키는 `chains.json`에 조회할 체인 목록을 정의

```
[
  { "name": "Ethereum Sepolia", "chainId": 11155111, "url": "https://eth-sepolia.blockscout.com" },
  { "name": "PayChain Testnet", "chainId": 42472, "url": "https://explorer.paychain-test.payprotocol.io" }
]
```


## [Excalidraw](https://mcp.excalidraw.com)

Claude code 추가:
```
claude mcp add --scope project --transport http \
  excalidraw https://mcp.excalidraw.com
```

```
{
  "mcpServers": {
    "excalidraw": {
      "type": "http",
      "url": "https://mcp.excalidraw.com"
    }
  }
}
```
HTTP 트랜스포트 원격 MCP 서버 — Excalidraw 다이어그램 생성·편집


## [Context7](https://github.com/upstash/context7)

Claude code 추가:
```
claude mcp add --scope project --transport http \
  --header "CONTEXT7_API_KEY: <YOUR_API_KEY>" \
  context7 https://mcp.context7.com/mcp
```

```
{
  "mcpServers": {
    "context7": {
      "type": "http",
      "url": "https://mcp.context7.com/mcp",
      "headers": {
        "CONTEXT7_API_KEY": "<YOUR_API_KEY>"
      }
    }
  }
}
```
라이브러리·프레임워크·SDK의 최신 공식 문서와 코드 예제를 실시간으로 가져오는 원격 MCP 서버 — `CONTEXT7_API_KEY`에 본인 API 키 설정


## [draw.io](https://github.com/jgraph/drawio-mcp)

설치 명령어: `npx @drawio/mcp`

Claude code 추가:
```
claude mcp add --scope project \
  drawio -- npx @drawio/mcp
```

```
{
  "mcpServers": {
    "drawio": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "@drawio/mcp"
      ]
    }
  }
}
```
LLM이 draw.io 다이어그램을 생성·편집하는 공식 MCP 서버 — `create_diagram`(XML/CSV/Mermaid 렌더링), `search_shapes`(AWS·Azure·GCP·UML·BPMN 등 10,000+ 셰이프 검색), ELK 자동 레이아웃 지원

---