# 하이퍼세븐 캐드 · HyperSeven CAD

도면부터 BIM까지, 하나의 모델로. DWG·SKP·3DM·IFC 파일을 오가던 작업을 한 화면에서 이어 가는 캐드입니다. 하이퍼세븐(HyperSeven)은 하이퍼세븐랩스(HyperSeven Labs)의 제품입니다.

- 홈페이지: https://hypersevenlabs.com/cad
- 설치: 지금 판은 **1.8.5**입니다. 윈도우는 [Microsoft Store](https://apps.microsoft.com/detail/9N3V14L2F5MW)에서 받습니다(스토어는 심사를 거쳐 조금 늦게 새 판으로 바뀝니다). 맥(Apple Silicon·인텔)과 윈도우 설치 파일(.exe)·.zip 은 이 저장소의 [Releases](../../releases)에 있습니다. 리눅스(x86_64·arm64)는 창 없이 도는 명령줄과 MCP 서버를 .tar.gz 로 냅니다.
- 문의·버그 알리기: [Issues](../../issues), 또는 앱 안 **도움말 → 불편 신고(⌘⇧F)**
- 회사·기관·단체 맞춤 도입, 후원·투자 문의: hypersevenlabs@gmail.com (자세히: https://hypersevenlabs.com/business)

이 저장소에는 설치 파일만 있습니다.

## 해 볼 것

- 시작 화면의 **예제 둘러보기**: 건축 넷(목구조 오피스, 핀 파사드 오피스, 마을 도서관, 중정 주택)과 기계 부품도, 가구·그릇, 다리, 설비, 지형까지 12 가지.
- DWG·DXF·SKP·3DM·RVT·IFC·PDF 등을 끌어다 놓아 엽니다. DWG·DXF 는 층·종이 공간·유형 표·블록을 그대로 되씁니다.
- 익숙한 명령 이름과 단축키를 씁니다. 키 방식은 설정에서 고릅니다. 한글로도 찾을 수 있습니다(⌘K).
- 기획에서 운영까지의 일 열여섯 가지(요구 · 피난 · 구조 해석 · 단열 · 일조 · 물량 · 내역 · 공정표 · 현장 · 확인 · 인계 · 운영 등)를 같은 모델에서 모듈로 합니다. 찾기(⌘K)에서 이름으로 엽니다.
- AI 와 함께 씁니다. 앱 안의 하이퍼 AI 는 로그인하고 내 API 키(Claude · GPT · Gemini 가운데 하나)를 넣으면 쓸 수 있습니다. Claude 같은 에이전트를 MCP 로 연결할 수도 있습니다(아래).

## AI 에이전트 연결(MCP)

앱에 MCP 서버가 들어 있습니다. 맥에서 Claude Code 에 붙이려면:

```bash
claude mcp add hyperseven-cad -- "/Applications/HyperSeven CAD.app/Contents/MacOS/supercad" mcp
```

리눅스에서는 압축을 푼 폴더의 `supercad` 를 부릅니다. glibc 2.28 이상(Debian 11, RHEL 8 부터 시험함)이면 되고, 화면과 그래픽카드가 없어도 됩니다. 3D 그림만 그래픽 드라이버(`mesa-vulkan-drivers`, Debian 12 · Ubuntu 22.04 · RHEL 9 부터, arm64 의 RHEL 은 10 부터)가 있어야 합니다.

```bash
claude mcp add hyperseven-cad -- /opt/HyperSeven-CAD-1.8.5-linux-x64/supercad mcp
```

윈도우와 다른 에이전트의 설정은 앱의 AI 창 [연결 방법]에 있습니다. 앱 창이 떠 있으면 에이전트가 그 창의 문서를 사람이 보는 앞에서 고칩니다. 에이전트가 바꾼 것은 제안(보라)으로 남고, 사람이 수락하거나 거부합니다.

## 문제·불편 알림

오류가 나거나 막힌 순간(찾았는데 없는 명령, 바로 되돌린 명령 같은 것)은 **도면 내용 없이** 자동으로 알립니다. 처음부터 켜져 있고, 따로 묻지 않습니다.
- 처음 실제로 보낼 때 화면 오른쪽 아래에 한 줄로 알리고, 그 자리에서 [보내는 내용]을 보거나 [끄기]를 누를 수 있습니다.
- 판·운영체제·최근 명령 이름·오류 글(경로는 지움)·횟수만 보냅니다.
- 도면 내용·파일 이름·경로는 보내지 않습니다.
- 설정 → 일반 → 함께 고치기에서 언제든 끄고 켜며, 보내는 내용을 볼 수 있습니다. 끄면 보내지 않습니다.

AutoCAD·Revit 은 Autodesk, SketchUp 은 Trimble, Rhino·Grasshopper 는 Robert McNeel & Associates, Archicad 는 Graphisoft 의 상표입니다. 하이퍼세븐 캐드는 이 회사들과 관계가 없습니다.
