<p align="center">
  <img src="assets/icon.png" width="120" alt="뉴런 스튜디오 Logo" />
</p>

<h1 align="center">뉴런 스튜디오 (Neuron Studio)</h1>

<p align="center">
  <strong>AI 자동화 유튜브 스튜디오 · 100% Local · 100% Offline · 무료</strong><br/>
  VS Code / Cursor 확장 프로그램. CEO 아래 7명의 AI 에이전트가 한 팀으로,<br/>
  <strong>주 5편 자동 영상 → 구독 10만</strong>을 향해 24시간 일하는 1인 유튜브 스튜디오 OS.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue" alt="version" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="license" />
  <img src="https://img.shields.io/badge/team-7_AI_Agents-purple" alt="team" />
  <img src="https://img.shields.io/badge/engine-Ollama%20%7C%20LM%20Studio-orange" alt="engine" />
</p>

---

## 🌟 Overview

뉴런 스튜디오는 1인 유튜브 크리에이터를 위한 **AI 자동화 스튜디오**입니다.
내 지식·결정 로그·메모리를 컨텍스트로, CEO가 작업을 분배하고 전문 에이전트들이
기획 → 스크립트 → BGM → 썸네일 → 운영 → 수익화까지 한 파이프라인으로 굴립니다.
모든 연산은 로컬(Ollama / LM Studio)에서 일어나며, 회사의 두뇌는 깃허브에 자동 백업됩니다.

---

## 👥 The Team (에이전트 팀)

| 에이전트 | 역할 | 담당 |
|:--|:--|:--|
| 🧭 **CEO** | Chief Executive Agent | 오케스트레이션·작업 분해·다음 액션 결정 |
| 📺 **레오** | Head of YouTube | 트렌드 분석·영상 기획서·제목·후크·구조 |
| ✍️ **Writer** | Copywriter | 풀 스크립트·후크·캡션·CTA |
| 🎵 **루나** | Sound Director | 영상 BGM 자동 생성(로컬 모델)·영상 합성 |
| 🎨 **Designer** | Lead Designer | 썸네일 컨셉 3안·브랜드 비주얼 시스템 |
| 📱 **영숙** | Personal Assistant | 일정·업로드·데일리 브리핑·텔레그램 보고 |
| 💼 **현빈** | Head of Business | 수익화 모델·가격 전략·KPI 설계 |

---

## ⚡ Core Features

### 1. 🎬 영상 제작 파이프라인 자동화
기획(레오) → 스크립트(Writer) → BGM(루나) → 썸네일(Designer) → 업로드/운영(영숙) → 수익화(현빈)를
한 흐름으로 연결합니다. CEO가 명령을 분해해 알맞은 에이전트에게 라우팅합니다.

### 2. 🧠 제2의 두뇌 (Second Brain)
내 지식 폴더(`~/.connect-ai-brain`)의 `.md` 파일이 에이전트의 컨텍스트가 됩니다.
자료가 쌓일수록 기획·스크립트·썸네일 품질이 올라갑니다.

### 3. ☁️ 클라우드 동기화 (Auto-Git Sync)
파일 생성 즉시 에이전트가 스스로 `git add · commit · push`를 수행합니다.

### 4. 🌞 24시간 자율 사이클
자리를 비우면 CEO가 회사 목표·각 에이전트 개인 목표를 검토해 자동으로 다음 한 스텝을 실행합니다.

### 5. 🔗 설치형 모델 자동 감지
Ollama / LM Studio에 설치된 모델을 자동 감지해 드롭다운에 연결합니다.

---

## 📥 Installation (설치 방법)

### 빌드해서 설치 (Build from Source)
```bash
git clone https://github.com/dytjq0123/connect-ai_company.git
cd connect-ai_company
npm install
npm run compile
npx vsce package
```
생성된 `.vsix`를 VS Code에서 `Cmd+Shift+P` → **Extensions: Install from VSIX** 로 설치합니다.

---

## ⚙️ Engine Setup (엔진 설정)

### ✅ LM Studio (Apple Silicon, Windows) — 권장
1. [lmstudio.ai](https://lmstudio.ai/) 설치
2. Gemma 3 / Llama 3 / Qwen 등 원하는 모델 로드
3. **Developer 탭(`<>`)** → **Start Server**
4. 뉴런 스튜디오 ⚙️ 설정에서 엔진을 "LM Studio"로 선택

### ✅ Ollama (Mac, Linux)
```bash
brew install ollama
ollama pull gemma3
```
뉴런 스튜디오 설정을 "Ollama"로 바꾸면 끝.

---

## 🔒 Privacy

- **Zero Cloud API:** 작업 내용이 외부 클라우드를 타지 않습니다.
- **Zero Telemetry:** 모든 연산은 100% 로컬 추론 환경에서 이루어집니다.

---

<p align="center">
  <strong>뉴런 스튜디오 — 나만의 AI 자동화 유튜브 스튜디오</strong>
</p>
