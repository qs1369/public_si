[Uploading index.html…]()
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="기술을 사람의 언어로 번역하는 커뮤니케이터, 정설인의 크루 프로필">
<title>정설인 | Crew Profile</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700&family=Noto+Sans+KR:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #050816;
    --panel: rgba(16, 26, 56, 0.68);
    --cyan: #00F0FF;
    --cyan-soft: #7FF7FF;
    --violet: #9D4EDD;
    --violet-soft: #C9A7F5;
    --text: #DCE8F7;
    --text-dim: #A3B4CC;
    --text-mute: #7F93B0;
    --green: #5DF5A0;
    --font-ko: "Noto Sans KR", "Apple SD Gothic Neo", "Malgun Gothic", sans-serif;
    --font-sf: "Orbitron", "Noto Sans KR", monospace;
    --font-mono: "Consolas", "SFMono-Regular", "Menlo", monospace;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    background: radial-gradient(ellipse at 20% 0%, #0E1440 0%, var(--bg) 55%) fixed, var(--bg);
    color: var(--text);
    font-family: var(--font-ko);
    line-height: 1.7;
    min-height: 100vh;
    overflow-x: hidden;
    word-break: keep-all;
  }

  #sky { position: fixed; inset: 0; width: 100%; height: 100%; z-index: 0; pointer-events: none; }
  .wrap { position: relative; z-index: 1; max-width: 1120px; margin: 0 auto; padding: 0 20px; }

  .label {
    font-family: var(--font-sf);
    font-size: 11px;
    letter-spacing: 2px;
    color: var(--cyan);
    text-transform: uppercase;
  }
  .label.violet { color: var(--violet-soft); }

  /* Hero */
  .hero { min-height: 88vh; display: flex; flex-direction: column; justify-content: center; padding: 80px 0 40px; }
  .boot {
    font-family: var(--font-mono);
    font-size: 14px;
    color: var(--cyan-soft);
    white-space: pre-line;
    min-height: 4.8em;
    line-height: 1.6;
  }
  .boot::after { content: "▋"; animation: blink 0.9s steps(1) infinite; color: var(--cyan); }
  .boot.done::after { display: none; }
  .name {
    font-size: clamp(40px, 9vw, 76px);
    font-weight: 700;
    letter-spacing: 6px;
    color: #fff;
    margin: 18px 0 8px;
    text-shadow: 0 0 18px rgba(0, 240, 255, 0.55), 0 0 42px rgba(0, 240, 255, 0.25);
  }
  .tagline { font-size: clamp(17px, 3.4vw, 24px); color: var(--violet-soft); font-weight: 500; }
  .sub { font-size: clamp(14px, 2.6vw, 17px); color: var(--text-dim); margin-top: 8px; }
  .scroll-hint { margin-top: 48px; font-family: var(--font-sf); font-size: 11px; letter-spacing: 3px; color: var(--text-mute); animation: float 2.4s ease-in-out infinite; }

  /* Card */
  .card {
    position: relative;
    background: var(--panel);
    border: 1px solid rgba(0, 240, 255, 0.45);
    border-radius: 14px;
    padding: 22px;
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    box-shadow: 0 0 0 1px rgba(0, 240, 255, 0.05), 0 0 22px rgba(0, 240, 255, 0.12), inset 0 0 24px rgba(0, 240, 255, 0.05);
    transition: box-shadow 0.3s, border-color 0.3s;
  }
  .card::before, .card::after {
    content: "";
    position: absolute;
    width: 14px; height: 14px;
    border: 2px solid var(--cyan);
    filter: drop-shadow(0 0 4px var(--cyan));
  }
  .card::before { top: -2px; left: -2px; border-right: 0; border-bottom: 0; border-top-left-radius: 14px; }
  .card::after { bottom: -2px; right: -2px; border-left: 0; border-top: 0; border-bottom-right-radius: 14px; }
  .card:hover { border-color: rgba(0, 240, 255, 0.8); box-shadow: 0 0 30px rgba(0, 240, 255, 0.25), inset 0 0 24px rgba(0, 240, 255, 0.07); }
  .card.violet { border-color: rgba(157, 78, 221, 0.75); box-shadow: 0 0 26px rgba(157, 78, 221, 0.22), inset 0 0 24px rgba(157, 78, 221, 0.07); }
  .card.violet::before, .card.violet::after { border-color: var(--violet); filter: drop-shadow(0 0 4px var(--violet)); }

  .card h3 { font-size: 20px; font-weight: 700; color: #fff; margin: 10px 0 4px; }
  .card p.body { font-size: 15px; color: var(--text); margin-top: 10px; }

  section { margin-bottom: 26px; }
  .section-title { font-family: var(--font-sf); font-size: 12px; letter-spacing: 3px; color: var(--cyan); margin: 46px 0 16px; }
  .section-title span { color: var(--text-mute); font-family: var(--font-ko); letter-spacing: 0; margin-left: 8px; }

  /* Profile + mission */
  .intro-grid { display: grid; grid-template-columns: 1fr; gap: 20px; }
  .pass-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; gap: 10px; }
  .status { font-family: var(--font-sf); font-size: 11px; color: var(--green); letter-spacing: 1px; white-space: nowrap; }
  .status::before { content: "●"; margin-right: 6px; animation: pulse 1.6s ease-in-out infinite; display: inline-block; }
  .row { display: flex; justify-content: space-between; gap: 12px; padding: 8px 0; border-bottom: 1px dashed rgba(0, 240, 255, 0.2); font-size: 15px; }
  .row .k { font-family: var(--font-sf); font-size: 11px; letter-spacing: 1px; color: var(--text-mute); padding-top: 3px; }
  .row .v { text-align: right; }
  .motto { font-size: 15px; color: var(--violet-soft); font-style: italic; margin: 16px 0; }
  .pass-foot { display: flex; justify-content: space-between; align-items: flex-end; gap: 12px; border-top: 1px dashed rgba(0, 240, 255, 0.4); padding-top: 16px; }
  .barcode { display: block; width: 170px; max-width: 100%; height: 40px; }
  .crew-id { font-family: var(--font-sf); font-size: 13px; letter-spacing: 2px; color: var(--cyan); margin-top: 6px; }
  .launch { text-align: right; }
  .launch .k { font-family: var(--font-sf); font-size: 10px; letter-spacing: 1px; color: var(--text-mute); }
  .launch .v { font-family: var(--font-mono); font-size: 15px; }

  /* Flip modules */
  .modules { display: grid; grid-template-columns: 1fr; gap: 20px; }
  .flip { perspective: 1200px; cursor: pointer; outline: none; border-radius: 14px; }
  .flip:focus-visible { box-shadow: 0 0 0 2px var(--cyan); }
  .flip-inner { display: grid; transition: transform 0.7s cubic-bezier(.2, .7, .2, 1); transform-style: preserve-3d; height: 100%; }
  .flip.on .flip-inner { transform: rotateY(180deg); }
  .face { grid-area: 1 / 1; backface-visibility: hidden; -webkit-backface-visibility: hidden; display: flex; flex-direction: column; }
  .face.back { transform: rotateY(180deg); }
  .icon { font-size: 30px; line-height: 1; margin-top: 10px; }
  .lead { font-size: 16px; color: var(--text-dim); }
  .tags { margin-top: auto; padding-top: 16px; }
  .tag, .skill { display: inline-block; font-size: 12px; padding: 3px 10px; border-radius: 999px; margin: 6px 6px 0 0; }
  .tag { background: rgba(0, 240, 255, 0.12); color: var(--cyan-soft); border: 1px solid rgba(0, 240, 255, 0.25); }
  .skill { background: rgba(157, 78, 221, 0.2); color: #DEC4FF; border: 1px solid rgba(157, 78, 221, 0.45); }
  .flip-hint { font-family: var(--font-sf); font-size: 10px; letter-spacing: 2px; color: var(--text-mute); margin-top: 14px; }
  .hud { font-family: var(--font-mono); font-size: 12px; color: var(--cyan); margin-top: 4px; }
  .hud-wrap { margin-top: 14px; padding-top: 10px; border-top: 1px dashed rgba(0, 240, 255, 0.25); }

  /* Protocol */
  .protocol .declare { font-size: clamp(17px, 2.6vw, 21px); line-height: 1.85; color: #fff; margin-top: 14px; }
  .protocol .pledge { font-size: 15px; line-height: 1.9; color: var(--text-dim); margin-top: 16px; }
  .hl { color: var(--cyan); font-weight: 700; text-shadow: 0 0 10px rgba(0, 240, 255, 0.5); }

  /* Footer */
  footer { text-align: center; padding: 60px 0 50px; }
  footer .await { font-family: var(--font-sf); font-size: 12px; letter-spacing: 2px; color: var(--violet-soft); margin-top: 6px; animation: blink 1.4s steps(1) infinite; }
  footer .copy { font-size: 12px; color: var(--text-mute); margin-top: 10px; }
  .top-btn {
    margin-top: 22px;
    background: transparent;
    color: var(--cyan);
    border: 1px solid rgba(0, 240, 255, 0.5);
    border-radius: 999px;
    padding: 8px 20px;
    font-family: var(--font-ko);
    font-size: 14px;
    cursor: pointer;
    transition: background 0.2s, box-shadow 0.2s;
  }
  .top-btn:hover { background: rgba(0, 240, 255, 0.1); box-shadow: 0 0 16px rgba(0, 240, 255, 0.35); }

  /* Scroll reveal */
  .reveal { opacity: 0; transform: translateY(28px); transition: opacity 0.8s ease, transform 0.8s ease; }
  .reveal.show { opacity: 1; transform: none; }

  @keyframes blink { 50% { opacity: 0; } }
  @keyframes pulse { 50% { opacity: 0.3; } }
  @keyframes float { 50% { transform: translateY(6px); } }

  /* Tablet / PC */
  @media (min-width: 760px) {
    .intro-grid { grid-template-columns: 1fr 1fr; }
    .card { padding: 28px; }
  }
  @media (min-width: 980px) {
    .modules { grid-template-columns: repeat(3, 1fr); }
  }

  /* ===== Calendar shortcut: shooting star ===== */
  .cal-fab {
    --size: 116px;
    position: fixed; right: 26px; top: 50%; z-index: 20;
    width: var(--size); height: var(--size); margin-top: calc(var(--size) / -2);
    display: flex; align-items: center; justify-content: center;
    border-radius: 50%; text-decoration: none; outline: none;
    background: radial-gradient(circle, rgba(127, 247, 255, 0.28) 0%, rgba(0, 240, 255, 0.08) 45%, transparent 70%);
    opacity: 0; /* 페이지가 화면에 보일 때 JS가 .falling을 붙여 낙하 시작 */
  }
  /* 대각선(좌상단 → 우하단)으로 유성우와 함께 떨어지다가 자리에 안착 */
  .cal-fab.falling { animation: star-fall 2.4s cubic-bezier(.3, .6, .35, 1) both; }
  .cal-fab .tail {
    position: absolute; left: 50%; top: 50%;
    width: 240px; height: 4px; margin-top: -2px;
    border-radius: 999px;
    transform-origin: 0 50%;
    transform: rotate(210deg) scaleX(1);
    background: linear-gradient(90deg, rgba(255, 255, 255, 0.95) 0%, rgba(127, 247, 255, 0.75) 18%, rgba(157, 78, 221, 0.35) 55%, transparent 100%);
    filter: blur(0.6px) drop-shadow(0 0 6px rgba(0, 240, 255, 0.8));
    pointer-events: none;
  }
  .cal-fab.falling .tail { animation: tail-fade 0.7s ease-out 2.3s both; }
  .cal-fab .core {
    position: relative; width: 88px; height: 88px; display: block;
    filter: drop-shadow(0 0 6px rgba(255, 255, 255, 0.9)) drop-shadow(0 0 16px rgba(0, 240, 255, 0.85));
    transition: transform 0.3s;
  }
  .cal-fab .core svg { width: 100%; height: 100%; display: block; overflow: visible; }
  .cal-fab .cal-emoji {
    /* 별의 기하학적 중심(viewBox 12,12)에 정렬 */
    position: absolute; inset: 0;
    display: flex; align-items: center; justify-content: center;
    font-size: 21px; line-height: 1;
    font-family: "Segoe UI Emoji", "Apple Color Emoji", "Noto Color Emoji", sans-serif;
  }
  /* 착지 순간 퍼지는 충격파 링 */
  .cal-fab::before, .cal-fab::after {
    content: ""; position: absolute; inset: 0; border-radius: 50%;
    border: 2px solid rgba(127, 247, 255, 0.9);
    opacity: 0; pointer-events: none;
  }
  .cal-fab::after { border-color: rgba(201, 167, 245, 0.8); }
  .cal-fab.falling::before { animation: impact 0.9s ease-out 2.3s both; }
  .cal-fab.falling::after { animation: impact 0.9s ease-out 2.45s both; }
  .cal-fab.falling .core { animation: twinkle 2.8s ease-in-out 3.2s infinite; }
  .cal-fab em {
    position: absolute; right: calc(var(--size) + 10px); top: 50%; transform: translateY(-50%);
    font-family: var(--font-sf); font-style: normal; font-size: 11px; letter-spacing: 2px;
    color: var(--cyan); white-space: nowrap; padding: 6px 12px; border-radius: 999px;
    background: var(--panel); border: 1px solid rgba(0, 240, 255, 0.45);
    opacity: 0; pointer-events: none; transition: opacity 0.25s;
  }
  .cal-fab:hover .core, .cal-fab:focus-visible .core { transform: scale(1.15) rotate(14deg); }
  .cal-fab:hover .tail, .cal-fab:focus-visible .tail { animation: tail-peek 0.5s ease-out forwards; }
  .cal-fab:hover em, .cal-fab:focus-visible em { opacity: 1; }
  .cal-fab:focus-visible { box-shadow: 0 0 0 2px var(--cyan); }

  @keyframes star-fall {
    0%   { transform: translate(-1100px, -635px) scale(0.55); opacity: 0; }
    10%  { opacity: 1; }
    82%  { transform: translate(10px, 6px) scale(1.08); }
    100% { transform: translate(0, 0) scale(1); opacity: 1; }
  }
  @keyframes tail-fade {
    from { transform: rotate(210deg) scaleX(1); opacity: 1; }
    to   { transform: rotate(210deg) scaleX(0); opacity: 0; }
  }
  @keyframes tail-peek {
    from { transform: rotate(210deg) scaleX(0); opacity: 0; }
    to   { transform: rotate(210deg) scaleX(0.3); opacity: 0.9; }
  }
  @keyframes impact {
    0%   { transform: scale(0.5); opacity: 0.95; }
    100% { transform: scale(2.4); opacity: 0; }
  }
  @keyframes twinkle {
    0%, 100% { transform: scale(1); filter: drop-shadow(0 0 6px rgba(255,255,255,.9)) drop-shadow(0 0 16px rgba(0,240,255,.85)); }
    50%      { transform: scale(1.07); filter: drop-shadow(0 0 9px rgba(255,255,255,1)) drop-shadow(0 0 26px rgba(0,240,255,1)); }
  }

  @media (max-width: 759px) {
    .cal-fab { --size: 94px; right: 6px; }
    .cal-fab .core { width: 70px; height: 70px; }
    .cal-fab .cal-emoji { font-size: 17px; }
    .cal-fab .tail { width: 160px; }
    .cal-fab em { display: none; }
  }
  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { animation: none !important; transition: none !important; }
    .reveal { opacity: 1; transform: none; }
    html { scroll-behavior: auto; }
    .cal-fab { opacity: 1; }
    .cal-fab .tail { display: none; }
  }
</style>
</head>
<body>
<canvas id="sky" aria-hidden="true"></canvas>

<div class="wrap">
  <header class="hero" id="top">
    <div class="boot" id="boot" aria-hidden="true"></div>
    <h1 class="name">정설인</h1>
    <p class="tagline">기술을 사람의 언어로 번역하는 커뮤니케이터</p>
    <p class="sub">복잡한 기술 이야기를 누구나 공감하는 메시지로 바꾸고 싶습니다.</p>
    <p class="scroll-hint">▼ SCROLL TO BOARD</p>
  </header>

  <main>
    <div class="intro-grid">
      <section class="card reveal" aria-label="탑승권 프로필">
        <div class="pass-head">
          <span class="label">Boarding Pass · Crew Profile</span>
          <span class="status">READY TO LAUNCH</span>
        </div>
        <div class="row"><span class="k">CREW NAME</span><span class="v">정설인</span></div>
        <div class="row"><span class="k">DIVISION</span><span class="v">영어학과 · Language Division</span></div>
        <div class="row"><span class="k">STATUS</span><span class="v">탑승 준비 완료</span></div>
        <p class="motto">"좋은 기술은 좋은 이야기를 만나야 세상에 닿는다."</p>
        <div class="pass-foot">
          <div>
            <svg class="barcode" id="barcode" viewBox="0 0 170 40" preserveAspectRatio="none" aria-hidden="true"></svg>
            <div class="crew-id">SF-19980731</div>
          </div>
          <div class="launch">
            <div class="k">LAUNCH DATE</div>
            <div class="v">1998.07.31</div>
          </div>
        </div>
      </section>

      <section class="card reveal" aria-label="지원 동기">
        <span class="label">Mission Briefing</span>
        <h3>왜 이 우주선에 타려 하는가</h3>
        <p class="body">IT 기술은 빠르게 발전하지만, 그 가치가 사람들에게 제대로 전달되지 않으면 세상을 바꾸지 못합니다.</p>
        <p class="body">영어학과에서 언어와 문화를 공부하며 같은 내용도 어떻게 전하느냐에 따라 전혀 다르게 받아들여진다는 것을 배웠습니다.</p>
        <p class="body">기술과 사람 사이를 잇는 커뮤니케이션 담당자로 성장하고 싶어 이 미션에 지원합니다.</p>
      </section>
    </div>

    <h2 class="section-title">// CORE MODULES<span>카드를 눌러 뒷면을 확인하세요</span></h2>
    <div class="modules">
      <div class="flip reveal" tabindex="0" role="button" aria-pressed="false" aria-label="영화 모듈 카드 뒤집기">
        <div class="flip-inner">
          <article class="card face">
            <span class="label">Module 01 · Cinema Archive</span>
            <div class="icon" aria-hidden="true">🎬</div>
            <h3>영화</h3>
            <p class="lead">스크린 너머의 이야기를 수집합니다.</p>
            <div class="tags"><span class="tag">#SF영화</span><span class="tag">#외계언어</span><span class="tag">#상상력</span></div>
            <p class="flip-hint">TAP TO DECODE ↻</p>
          </article>
          <article class="card violet face back">
            <span class="label violet">Cinema Archive · Detail</span>
            <p class="body">SF 영화는 낯선 기술과 세계를 두 시간 안에 관객이 믿고 공감하게 만듭니다. 그 힘은 스토리텔링에서 나옵니다.</p>
            <p class="body">영화를 보며 길러 온 "어떻게 하면 사람을 몰입시킬까"라는 감각을 브랜드와 서비스의 이야기를 만드는 데 쓰고 싶습니다.</p>
            <div class="tags"><span class="label violet">Skill ▸</span><br><span class="skill">스토리텔링</span><span class="skill">콘텐츠 기획</span><span class="skill">카피라이팅</span></div>
          </article>
        </div>
      </div>

      <div class="flip reveal" tabindex="0" role="button" aria-pressed="false" aria-label="로봇 모듈 카드 뒤집기">
        <div class="flip-inner">
          <article class="card face">
            <span class="label">Module 02 · Robotics Lab</span>
            <div class="icon" aria-hidden="true">🤖</div>
            <h3>로봇</h3>
            <p class="lead">사람을 이해하는 기술을 꿈꿉니다.</p>
            <div class="tags"><span class="tag">#휴머노이드</span><span class="tag">#AI대화</span><span class="tag">#인간과기계</span></div>
            <p class="flip-hint">TAP TO DECODE ↻</p>
          </article>
          <article class="card violet face back">
            <span class="label violet">Robotics Lab · Detail</span>
            <p class="body">로봇과 AI가 사람의 말을 이해하는 과정은 결국 언어의 문제입니다.</p>
            <p class="body">언어를 전공하며 익힌 "상대가 이해하는 방식으로 말하기"는 어려운 기술을 고객의 언어로 풀어내는 기술 커뮤니케이션의 핵심이라고 생각합니다.</p>
            <div class="tags"><span class="label violet">Skill ▸</span><br><span class="skill">기술 커뮤니케이션</span><span class="skill">고객 관점 메시지</span><span class="skill">UX 라이팅</span></div>
          </article>
        </div>
      </div>

      <div class="flip reveal" tabindex="0" role="button" aria-pressed="false" aria-label="우주 모듈 카드 뒤집기">
        <div class="flip-inner">
          <article class="card face">
            <span class="label">Module 03 · Deep Space Tech</span>
            <div class="icon" aria-hidden="true">🚀</div>
            <h3>우주</h3>
            <p class="lead">별을 향하는 기술, 그 중심의 로봇과 데이터.</p>
            <div class="tags"><span class="tag">#우주탐사로버</span><span class="tag">#인공위성</span><span class="tag">#우주데이터</span><span class="tag">#AI탐사</span></div>
            <p class="flip-hint">TAP TO DECODE ↻</p>
          </article>
          <article class="card violet face back">
            <span class="label violet">Deep Space Tech · Detail</span>
            <p class="body">우주 탐사는 탐사 로버와 인공위성이 보내는 데이터를 해석해 다음 경로를 정합니다. 마케팅도 같습니다.</p>
            <p class="body">데이터로 고객의 반응을 읽고, 영어 역량을 바탕으로 국경 너머의 고객까지 메시지를 넓혀 가는 커뮤니케이터가 되고 싶습니다.</p>
            <div class="tags"><span class="label violet">Skill ▸</span><br><span class="skill">데이터 기반 마케팅</span><span class="skill">글로벌 커뮤니케이션</span><span class="skill">영문 콘텐츠</span></div>
            <div class="hud-wrap" aria-hidden="true">
              <div class="hud">SIGNAL ▸ <span id="signal">▓▓▓▓▓▓░░ 75%</span></div>
              <div class="hud">DISTANCE ▸ <span id="distance">225,000,000</span> km</div>
            </div>
          </article>
        </div>
      </div>
    </div>

    <h2 class="section-title">// FINAL TRANSMISSION</h2>
    <section class="card violet protocol reveal" aria-label="입사 후 포부">
      <span class="label violet">Translation Protocol · 나의 역할</span>
      <p class="declare">영화는 미래를 상상하게 하고, 로봇은 그 미래를 만들고, 우주는 그 미래가 향할 곳입니다. 그리고 그 모든 것을 이어주는 것은 결국 <span class="hl">언어</span>입니다.</p>
      <p class="pledge">저는 영화에서 사람을 몰입시키는 이야기를, 로봇에서 기술을 이해하는 눈을, 우주에서 데이터로 길을 찾는 법을 배웠습니다. 이제 그 경험을 언어로 엮어, 회사가 만드는 미래가 더 많은 사람에게 정확하고 설레게 전해지도록 <span class="hl">번역하는 커뮤니케이터</span>가 되겠습니다.</p>
    </section>
  </main>

  <footer>
    <p class="label">End of Transmission</p>
    <p class="await">AWAITING YOUR RESPONSE...</p>
    <p class="copy">© 2026 정설인 · Crew Profile System v1.0</p>
    <button class="top-btn" id="topBtn" type="button">▲ 우주선 맨 위로</button>
  </footer>

  <a class="cal-fab" href="http://www.scnu-si.kro.kr/cal.html" target="_blank" rel="noopener" aria-label="내 일정 캘린더 열기">
    <span class="tail" aria-hidden="true"></span>
    <span class="core" aria-hidden="true">
      <svg viewBox="0 0 24 24">
        <defs>
          <radialGradient id="starFill" cx="50%" cy="45%" r="60%">
            <stop offset="0%" stop-color="#FFFFFF"/>
            <stop offset="55%" stop-color="#C8FBFF"/>
            <stop offset="100%" stop-color="#7FF7FF"/>
          </radialGradient>
        </defs>
        <path d="M12 1.6l3.05 6.3 6.95.85-5.1 4.8 1.3 6.85L12 17.05l-6.2 3.35 1.3-6.85-5.1-4.8 6.95-.85z" fill="url(#starFill)" stroke="#fff" stroke-width="0.5" stroke-linejoin="round"/>
      </svg>
      <span class="cal-emoji">📅</span>
    </span>
    <em>MY SCHEDULE</em>
  </a>
</div>

<script>
(function () {
  "use strict";
  var reduceMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;

  /* Sky: twinkling stars + meteor shower */
  var canvas = document.getElementById("sky");
  var ctx = canvas.getContext("2d");
  var stars = [];
  var meteors = [];
  var mouse = { x: 0, y: 0 };
  var dpr = Math.min(window.devicePixelRatio || 1, 2);
  // 유성 진행 방향: 좌상단 → 우하단 (30°). 캘린더 별똥별과 같은 각도
  var ANG = Math.PI / 6, DX = Math.cos(ANG), DY = Math.sin(ANG);
  var COLORS = ["255,255,255", "127,247,255", "201,167,245"];
  var nextSpawn = 0;

  function resize() {
    canvas.width = window.innerWidth * dpr;
    canvas.height = window.innerHeight * dpr;
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    var count = Math.round((window.innerWidth * window.innerHeight) / 6000);
    stars = [];
    for (var i = 0; i < count; i++) {
      stars.push({
        x: Math.random() * window.innerWidth,
        y: Math.random() * window.innerHeight,
        z: Math.random() * 0.8 + 0.2,
        r: Math.random() * 1.3 + 0.3,
        a: Math.random() * Math.PI * 2
      });
    }
  }

  function spawnMeteor(px, py) {
    var w = window.innerWidth, h = window.innerHeight;
    // 화면 위쪽 가장자리 또는 왼쪽 가장자리에서 출발 (좌표를 주면 그 위치에서)
    var fromTop = Math.random() < 0.7;
    var big = Math.random() < 0.18;
    meteors.push({
      x: px !== undefined ? px : (fromTop ? Math.random() * w * 1.1 - w * 0.2 : -40),
      y: py !== undefined ? py : (fromTop ? -40 : Math.random() * h * 0.6),
      len: big ? 220 + Math.random() * 120 : 90 + Math.random() * 110,
      speed: big ? 13 + Math.random() * 5 : 8 + Math.random() * 6,
      width: big ? 2.4 : 1 + Math.random() * 1.1,
      life: 0,
      maxLife: 70 + Math.random() * 60,
      color: COLORS[Math.floor(Math.random() * COLORS.length)]
    });
  }

  function drawMeteor(m) {
    var t = m.life / m.maxLife;
    var alpha = t < 0.15 ? t / 0.15 : 1 - Math.max(0, (t - 0.6) / 0.4);
    var tx = m.x - DX * m.len, ty = m.y - DY * m.len;
    var g = ctx.createLinearGradient(m.x, m.y, tx, ty);
    g.addColorStop(0, "rgba(255,255,255," + alpha + ")");
    g.addColorStop(0.2, "rgba(" + m.color + "," + alpha * 0.7 + ")");
    g.addColorStop(1, "rgba(" + m.color + ",0)");
    ctx.strokeStyle = g;
    ctx.lineWidth = m.width;
    ctx.lineCap = "round";
    ctx.beginPath();
    ctx.moveTo(m.x, m.y);
    ctx.lineTo(tx, ty);
    ctx.stroke();
    // 머리 부분 글로우
    var hg = ctx.createRadialGradient(m.x, m.y, 0, m.x, m.y, m.width * 4);
    hg.addColorStop(0, "rgba(255,255,255," + alpha + ")");
    hg.addColorStop(1, "rgba(" + m.color + ",0)");
    ctx.fillStyle = hg;
    ctx.beginPath();
    ctx.arc(m.x, m.y, m.width * 4, 0, Math.PI * 2);
    ctx.fill();
  }

  function draw(now) {
    var w = window.innerWidth, h = window.innerHeight;
    ctx.clearRect(0, 0, w, h);
    for (var i = 0; i < stars.length; i++) {
      var s = stars[i];
      s.y += s.z * 0.25;
      s.a += 0.02;
      if (s.y > h) { s.y = 0; s.x = Math.random() * w; }
      var ox = mouse.x * s.z * 12, oy = mouse.y * s.z * 12;
      var alpha = 0.45 + Math.sin(s.a) * 0.3;
      ctx.fillStyle = s.z > 0.85 ? "rgba(127,247,255," + alpha + ")" : "rgba(220,232,247," + alpha + ")";
      ctx.beginPath();
      ctx.arc(s.x + ox, s.y + oy, s.r * s.z + 0.2, 0, Math.PI * 2);
      ctx.fill();
    }

    if (!reduceMotion) {
      now = now || 0;
      if (now > nextSpawn) {
        spawnMeteor();
        if (Math.random() < 0.35) spawnMeteor(); // 가끔 두 개씩
        nextSpawn = now + 220 + Math.random() * 650;
      }
      for (var j = meteors.length - 1; j >= 0; j--) {
        var m = meteors[j];
        m.x += DX * m.speed;
        m.y += DY * m.speed;
        m.life++;
        if (m.life > m.maxLife || m.x - DX * m.len > w || m.y - DY * m.len > h) {
          meteors.splice(j, 1);
          continue;
        }
        drawMeteor(m);
      }
      requestAnimationFrame(draw);
    }
  }

  window.addEventListener("resize", function () { resize(); if (reduceMotion) draw(); });
  window.addEventListener("mousemove", function (e) {
    mouse.x = e.clientX / window.innerWidth - 0.5;
    mouse.y = e.clientY / window.innerHeight - 0.5;
  });
  resize();
  draw();

  /* Calendar star: 페이지가 실제로 보일 때 유성우 무리와 함께 낙하 */
  var fab = document.querySelector(".cal-fab");
  function meteorBurst() {
    var w = window.innerWidth, h = window.innerHeight;
    for (var k = 0; k < 7; k++) {
      (function (k) {
        setTimeout(function () {
          // 별의 낙하 경로 주변(좌상단 쪽)에서 출발하도록 분산
          spawnMeteor(w * (0.05 + Math.random() * 0.7) - h * 0.3, -40 - Math.random() * 80);
        }, k * 140 + Math.random() * 120);
      })(k);
    }
  }
  function launchStar() {
    if (reduceMotion || fab.classList.contains("falling")) return;
    setTimeout(function () {
      fab.classList.add("falling");
      meteorBurst();
    }, 800);
  }
  if (document.visibilityState === "visible") {
    launchStar();
  } else {
    document.addEventListener("visibilitychange", function onVis() {
      if (document.visibilityState === "visible") {
        document.removeEventListener("visibilitychange", onVis);
        launchStar();
      }
    });
  }

  /* Boot typing */
  var lines = ["> SYSTEM BOOT...", "> SCANNING CANDIDATE DATABASE...", "> IDENTIFIED: 정설인"];
  var boot = document.getElementById("boot");
  if (reduceMotion) {
    boot.textContent = lines.join("\n");
    boot.classList.add("done");
  } else {
    var li = 0, ci = 0, done = "";
    (function type() {
      if (li >= lines.length) { boot.classList.add("done"); return; }
      var line = lines[li];
      if (ci < line.length) {
        ci++;
        boot.textContent = done + line.slice(0, ci);
        setTimeout(type, 45);
      } else {
        done += line + "\n";
        li++; ci = 0;
        setTimeout(type, 320);
      }
    })();
  }

  /* Barcode */
  var svgNS = "http://www.w3.org/2000/svg";
  var bc = document.getElementById("barcode");
  var x = 0;
  while (x < 168) {
    var bw = [1, 1, 2, 3][Math.floor(Math.random() * 4)];
    var rect = document.createElementNS(svgNS, "rect");
    rect.setAttribute("x", x);
    rect.setAttribute("y", 0);
    rect.setAttribute("width", bw);
    rect.setAttribute("height", 40);
    rect.setAttribute("fill", "#DCE8F7");
    bc.appendChild(rect);
    x += bw + [1, 2, 3][Math.floor(Math.random() * 3)];
  }

  /* Flip cards */
  var flips = document.querySelectorAll(".flip");
  Array.prototype.forEach.call(flips, function (card) {
    function toggle() {
      var on = card.classList.toggle("on");
      card.setAttribute("aria-pressed", on ? "true" : "false");
    }
    card.addEventListener("click", toggle);
    card.addEventListener("keydown", function (e) {
      if (e.key === "Enter" || e.key === " ") { e.preventDefault(); toggle(); }
    });
  });

  /* Scroll reveal */
  var revealEls = document.querySelectorAll(".reveal");
  if ("IntersectionObserver" in window && !reduceMotion) {
    var io = new IntersectionObserver(function (entries) {
      entries.forEach(function (entry, idx) {
        if (entry.isIntersecting) {
          var el = entry.target;
          setTimeout(function () { el.classList.add("show"); }, idx * 120);
          io.unobserve(el);
        }
      });
    }, { threshold: 0.15 });
    Array.prototype.forEach.call(revealEls, function (el) { io.observe(el); });
  } else {
    Array.prototype.forEach.call(revealEls, function (el) { el.classList.add("show"); });
  }

  /* HUD signal */
  var sig = document.getElementById("signal");
  var dist = document.getElementById("distance");
  setInterval(function () {
    var v = Math.round(70 + Math.random() * 20);
    var n = Math.round(v / 12.5);
    sig.textContent = "▓".repeat(n) + "░".repeat(8 - n) + " " + v + "%";
    dist.textContent = (225000000 + Math.round(Math.random() * 90000)).toLocaleString("ko-KR");
  }, 1500);

  /* Back to top */
  document.getElementById("topBtn").addEventListener("click", function () {
    window.scrollTo({ top: 0, behavior: reduceMotion ? "auto" : "smooth" });
  });
})();
</script>
</body>
</html>
