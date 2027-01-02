# HyperSeven CAD

[English](#english) · [日本語](#日本語) · [한국어](#한국어)

## English

One app for drawings, 3D modeling and BIM. It opens DWG, DXF, SKP, 3DM, IFC and STEP files and keeps the work in one model. HyperSeven CAD is made by HyperSeven Labs.

- Website and manual: https://hypersevenlabs.com/cad
- Current version: **2027.0.1**. On Windows, get it from the [Microsoft Store](https://apps.microsoft.com/detail/9N3V14L2F5MW), which updates a little later after review. Installers for macOS (Apple silicon and Intel) and Windows (.exe, .zip) are in [Releases](../../releases). For Linux (x86_64, arm64) there is a command line and MCP server without a window (.tar.gz).
- Questions and problems: [Issues](../../issues), or **Help → Send feedback…** in the app
- Business inquiries: hypersevenlabs@gmail.com ([details](https://hypersevenlabs.com/business))

This repository holds the installers only. The app is under the HyperSeven Software License included in each download. The files you make are yours.

**Things to try**
- **Browse samples** on the start screen has 11 files: three buildings, a mechanical part drawing, furniture, vessels, a bridge, building services and terrain.
- Drag in a DWG, DXF, SKP, 3DM, RVT, IFC, STEP or PDF file to open it.
- Command names and shortcuts you already know work here. Choose the keyboard and mouse style in Settings, and search for any command with ⌘K or Ctrl+K.
- Modules for quantities, construction schedules, site records and handover use the same model.

**Connect an AI agent (MCP)**

The app includes an MCP server. To add it to Claude Code on macOS:

```bash
claude mcp add hyperseven-cad -- "/Applications/HyperSeven CAD.app/Contents/MacOS/supercad" mcp
```

On Linux, call `supercad` in the folder you unpacked. It needs glibc 2.28 or later and no display or graphics card. Only 3D pictures need a graphics driver (`mesa-vulkan-drivers`; Debian 12, Ubuntu 22.04 or RHEL 9 and later, RHEL 10 on arm64).

```bash
claude mcp add hyperseven-cad -- /opt/HyperSeven-CAD-2027.0.1-linux-x64/supercad mcp
```

For Windows and other agents, open the AI panel in the app and follow the connection steps. What an agent changes stays a proposal until you accept it.

**Problem reports**

When something fails or you get stuck, the app sends a report **without your drawing**. This is on by default. The app tells you the first time it sends one, and you can read what was sent or turn it off right there, or later in Settings. A report holds the version, the operating system, recent command names, the error text without file paths, and counts. It never holds drawings, file names or paths.

## 日本語

図面・3Dモデリング・BIMを1つのアプリで。DWG・DXF・SKP・3DM・IFC・STEPを開き、1つのモデルで作業を続けられます。HyperSeven CADはHyperSeven Labsの製品です。

- サイトとマニュアル: https://hypersevenlabs.com/ja/cad
- 現在のバージョンは**2027.0.1**です。Windows版は[Microsoft Store](https://apps.microsoft.com/detail/9N3V14L2F5MW)から入手できます（審査のため、更新は少し遅れます）。macOS（Appleシリコン・Intel）とWindowsのインストーラー（.exe・.zip）は[Releases](../../releases)にあります。Linux（x86_64・arm64）には、ウィンドウのないコマンドラインとMCPサーバー（.tar.gz）があります。
- お問い合わせと不具合の報告: [Issues](../../issues)、またはアプリの **ヘルプ → ご意見を送る…**

このリポジトリにはインストーラーだけを置いています。アプリには、ダウンロードに含まれるHyperSevenソフトウェア使用許諾が適用されます。作成したファイルはお客様のものです。

AIエージェントをつなぐ方法は、上の英語のコマンドと同じです。エージェントの変更は、承認するまで提案のままです。

問題が起きたときは、**図面を含まない**報告が自動で送られます。最初に送るときにお知らせし、その場でも設定でも止められます。図面・ファイル名・パスは送りません。

## 한국어

도면과 3D 모델링, BIM을 한 앱에서 합니다. DWG·DXF·SKP·3DM·IFC·STEP 파일을 열어 하나의 모델로 이어서 작업합니다. 하이퍼세븐 캐드는 하이퍼세븐랩스의 제품입니다.

- 홈페이지와 매뉴얼: https://hypersevenlabs.com/ko/cad
- 지금 판은 **2027.0.1**입니다. 윈도우는 [Microsoft Store](https://apps.microsoft.com/detail/9N3V14L2F5MW)에서 받습니다(심사를 거쳐 조금 늦게 새 판으로 바뀝니다). 맥(Apple Silicon·인텔)과 윈도우 설치 파일(.exe·.zip)은 [Releases](../../releases)에 있습니다. 리눅스(x86_64·arm64)는 창 없이 도는 명령줄과 MCP 서버(.tar.gz)를 냅니다.
- 문의와 불편 신고: [Issues](../../issues), 또는 앱의 **도움말 → 의견 보내기…**
- 회사·기관·단체 문의: hypersevenlabs@gmail.com ([자세히](https://hypersevenlabs.com/business))

이 저장소에는 설치 파일만 있습니다. 앱은 묶음에 든 하이퍼세븐 소프트웨어 사용권을 따릅니다. 만든 파일은 만든 사람의 것입니다.

AI 에이전트를 연결하는 법은 위 영어의 명령과 같습니다. 에이전트가 바꾼 것은 받기 전까지 제안으로 남습니다.

오류가 나거나 막히면 **도면 내용 없이** 자동으로 알립니다. 처음 보낼 때 화면에 알리고, 그 자리나 설정에서 끌 수 있습니다. 도면 내용과 파일 이름, 경로는 보내지 않습니다.

---

AutoCAD and Revit are trademarks of Autodesk, SketchUp of Trimble, Rhino and Grasshopper of Robert McNeel & Associates, and Archicad of Graphisoft. HyperSeven CAD is not affiliated with these companies.
