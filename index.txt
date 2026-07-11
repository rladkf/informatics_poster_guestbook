<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>정보윤리 포스터 한 줄 감상평</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Gaegu:wght@400;700&family=Gowun+Dodum&display=swap" rel="stylesheet">
<style>
  :root {
    --paper: #FAF7F0;
    --ink: #2E2E2E;
    --blue: #4A7FC1;
    --blue-soft: #D9E7F8;
    --sky: #A9C9EC;
    --yellow: #F6C34C;
    --yellow-soft: #FBE9BC;
    --coral: #F08A5D;
    --green: #6BAF6E;
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Gowun Dodum', sans-serif;
    color: var(--ink);
    background-color: var(--paper);
    background-image: radial-gradient(#E4DCCB 1px, transparent 1.5px);
    background-size: 26px 26px;
    min-height: 100vh;
    padding: 24px 16px 80px;
  }

  .wrap { max-width: 880px; margin: 0 auto; }

  /* ── 헤더 ─────────────────────────── */
  header { text-align: center; padding: 24px 0 8px; position: relative; }

  .top-motto {
    font-family: 'Gaegu', cursive;
    font-size: 18px;
    color: var(--blue);
    margin-bottom: 10px;
  }

  .doodle-row {
    font-size: 26px;
    letter-spacing: 14px;
    margin-bottom: 4px;
    user-select: none;
  }

  h1 {
    font-family: 'Gaegu', cursive;
    font-weight: 700;
    font-size: clamp(30px, 6vw, 46px);
    line-height: 1.25;
  }
  h1 .hl {
    background: linear-gradient(transparent 62%, var(--yellow-soft) 62%);
    padding: 0 4px;
  }

  /* 리본 배너 */
  .ribbon {
    display: inline-block;
    position: relative;
    margin-top: 18px;
    background: #fff;
    border: 2.5px solid var(--ink);
    border-radius: 4px 18px 6px 16px;
    padding: 8px 26px;
    font-family: 'Gaegu', cursive;
    font-size: 19px;
    box-shadow: 4px 4px 0 var(--blue-soft);
  }
  .ribbon::before, .ribbon::after {
    content: '';
    position: absolute;
    top: 8px;
    width: 26px; height: 26px;
    background: var(--sky);
    border: 2.5px solid var(--ink);
    z-index: -1;
  }
  .ribbon::before { left: -20px; transform: skewY(-12deg); border-radius: 6px 0 0 8px; }
  .ribbon::after  { right: -20px; transform: skewY(12deg); border-radius: 0 8px 6px 0; }

  .sub {
    margin-top: 18px;
    font-size: 15.5px;
    color: #5A5A5A;
    line-height: 1.7;
  }

  /* ── 손그림 카드 공통 ─────────────── */
  .sketch {
    background: #fff;
    border: 2.5px solid var(--ink);
    border-radius: 255px 18px 225px 18px / 18px 225px 18px 255px;
    box-shadow: 5px 6px 0 rgba(74, 127, 193, .22);
  }

  section { margin-top: 40px; }

  .sec-title {
    font-family: 'Gaegu', cursive;
    font-weight: 700;
    font-size: 27px;
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 16px;
    flex-wrap: wrap;
  }
  .sec-title .wave { display: inline-block; flex: 0 0 auto; }

  /* 실시간 연결 표시 */
  .live-badge {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    font-family: 'Gowun Dodum', sans-serif;
    font-size: 13px;
    background: #fff;
    border: 2px solid var(--ink);
    border-radius: 999px;
    padding: 2px 12px;
    color: var(--green);
  }
  .live-badge .dot {
    width: 9px; height: 9px;
    border-radius: 50%;
    background: var(--green);
    animation: blink 1.6s ease-in-out infinite;
  }
  @keyframes blink {
    0%, 100% { opacity: 1; }
    50%      { opacity: .25; }
  }

  /* ── 작성 폼 ──────────────────────── */
  .form-card { padding: 28px 26px 26px; }

  .row {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 12px;
    margin-bottom: 14px;
  }
  @media (max-width: 560px) {
    .row { grid-template-columns: repeat(2, 1fr); }
  }

  label {
    font-family: 'Gaegu', cursive;
    font-size: 17px;
    display: block;
    margin-bottom: 5px;
  }
  label .req { color: var(--coral); }

  select, input, textarea {
    width: 100%;
    font-family: 'Gowun Dodum', sans-serif;
    font-size: 15px;
    color: var(--ink);
    background: var(--paper);
    border: 2px solid var(--ink);
    border-radius: 10px 14px 10px 14px;
    padding: 9px 11px;
    outline: none;
    transition: box-shadow .15s, background .15s;
  }
  select:focus, input:focus, textarea:focus {
    background: #fff;
    box-shadow: 0 0 0 3px var(--blue-soft);
  }
  textarea { resize: vertical; min-height: 110px; line-height: 1.65; }

  .counter {
    text-align: right;
    font-size: 12.5px;
    color: #9a9a9a;
    margin-top: 4px;
  }

  /* 감상평 유의사항 박스 */
  .notice {
    background: var(--yellow-soft);
    border: 2px dashed var(--ink);
    border-radius: 12px 16px 12px 16px;
    padding: 12px 16px;
    margin-bottom: 10px;
  }
  .notice-title {
    font-family: 'Gaegu', cursive;
    font-weight: 700;
    font-size: 16.5px;
    margin-bottom: 6px;
  }
  .notice ul { margin: 0; padding-left: 18px; }
  .notice li { font-size: 13.5px; line-height: 1.75; }

  .submit-line {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 14px;
    margin-top: 16px;
    flex-wrap: wrap;
  }
  .hint { font-size: 13px; color: #8a8a8a; }

  button.submit {
    font-family: 'Gaegu', cursive;
    font-weight: 700;
    font-size: 20px;
    color: var(--ink);
    background: var(--yellow);
    border: 2.5px solid var(--ink);
    border-radius: 14px 40px 14px 40px / 40px 14px 40px 14px;
    padding: 10px 34px;
    cursor: pointer;
    box-shadow: 3px 4px 0 var(--ink);
    transition: transform .12s, box-shadow .12s;
  }
  button.submit:hover { transform: translate(-1px, -2px); box-shadow: 4px 6px 0 var(--ink); }
  button.submit:active { transform: translate(2px, 3px); box-shadow: 1px 1px 0 var(--ink); }
  button.submit:disabled { opacity: .55; cursor: wait; transform: none; }
  button.submit:focus-visible { outline: 3px dashed var(--blue); outline-offset: 3px; }

  /* ── 방명록 목록 ──────────────────── */
  .count-badge {
    font-family: 'Gowun Dodum', sans-serif;
    font-size: 14px;
    background: var(--blue-soft);
    border: 2px solid var(--ink);
    border-radius: 999px;
    padding: 2px 12px;
  }

  .entries {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    gap: 20px;
  }

  .note {
    position: relative;
    background: #fff;
    border: 2px solid var(--ink);
    border-radius: 14px 6px 16px 8px;
    padding: 34px 18px 16px;
    box-shadow: 3px 4px 0 rgba(0,0,0,.10);
  }
  .note:nth-child(3n+1) { transform: rotate(-1.1deg); background: #FFFDF5; }
  .note:nth-child(3n+2) { transform: rotate(0.9deg); }
  .note:nth-child(3n)   { transform: rotate(-0.4deg); background: #F7FAFF; }

  /* 새 글 등장 애니메이션 */
  @keyframes popIn {
    from { opacity: 0; transform: translateY(14px) scale(.96); }
    to   { opacity: 1; }
  }
  .note.new { animation: popIn .45s ease-out; }

  /* 마스킹 테이프 */
  .note::before {
    content: '';
    position: absolute;
    top: -12px;
    left: 50%;
    width: 84px; height: 24px;
    transform: translateX(-50%) rotate(-2deg);
    background: var(--sky);
    opacity: .85;
    border-left: 2px dashed rgba(255,255,255,.8);
    border-right: 2px dashed rgba(255,255,255,.8);
  }
  .note:nth-child(2n)::before { background: var(--yellow); transform: translateX(-50%) rotate(2deg); }

  .note .who {
    font-family: 'Gaegu', cursive;
    font-weight: 700;
    font-size: 18.5px;
    display: flex;
    align-items: baseline;
    gap: 8px;
    flex-wrap: wrap;
  }
  .note .who .tag {
    font-size: 13.5px;
    font-weight: 400;
    color: var(--blue);
  }
  .note .comment {
    margin-top: 8px;
    font-size: 14.5px;
    line-height: 1.7;
    white-space: pre-wrap;
    word-break: break-word;
  }
  .note .time {
    margin-top: 12px;
    font-size: 12px;
    color: #A0A0A0;
    text-align: right;
  }

  .empty, .loading {
    text-align: center;
    padding: 46px 16px;
    font-family: 'Gaegu', cursive;
    font-size: 21px;
    color: #8b8b8b;
  }
  .empty .big { font-size: 40px; display: block; margin-bottom: 8px; }

  /* 연필 로딩 애니메이션 */
  .loading .pencil {
    display: inline-block;
    font-size: 34px;
    animation: scribble 1s ease-in-out infinite;
  }
  @keyframes scribble {
    0%, 100% { transform: translateX(-10px) rotate(-8deg); }
    50%      { transform: translateX(10px) rotate(8deg); }
  }

  /* 토스트 */
  #toast {
    position: fixed;
    left: 50%;
    bottom: 30px;
    transform: translate(-50%, 20px);
    background: var(--ink);
    color: #fff;
    font-family: 'Gaegu', cursive;
    font-size: 18px;
    padding: 11px 26px;
    border-radius: 999px;
    opacity: 0;
    pointer-events: none;
    transition: opacity .25s, transform .25s;
    z-index: 10;
    max-width: 90vw;
    text-align: center;
  }
  #toast.show { opacity: 1; transform: translate(-50%, 0); }
  #toast.ok { background: var(--blue); }
  #toast.err { background: var(--coral); }

  footer {
    margin-top: 56px;
    text-align: center;
    font-family: 'Gaegu', cursive;
    font-size: 16px;
    color: #9a9a9a;
  }

  @media (prefers-reduced-motion: reduce) {
    .loading .pencil, .live-badge .dot { animation: none; }
    .note.new { animation: none; }
    * { transition: none !important; }
  }
</style>
</head>
<body>
<div class="wrap">

  <header>
    <div class="top-motto">디지털 세상 속 우리가 지켜야 할 가치, 함께 만들어가요 💙</div>
    <div class="doodle-row" aria-hidden="true">✏️ ⭐ 💡 ☁️ ⭐</div>
    <h1>정보윤리 포스터 <span class="hl">한 줄 감상평</span></h1>
    <div class="ribbon">2026 인천상정중 2학년 1학기 정보 수업 프로젝트</div>
    <p class="sub">
      2학년 학생들이 생성형 AI와 함께 만든 정보윤리 포스터, 잘 감상했나요?<br>
      마음에 남은 포스터와 그 이유를 방명록에 남겨 주세요! 🖍️
    </p>
  </header>

  <!-- 감상평 작성 -->
  <section>
    <div class="sec-title">
      <svg class="wave" width="30" height="14" viewBox="0 0 30 14" aria-hidden="true">
        <path d="M1 8 Q5 1 9 8 T17 8 T25 8" fill="none" stroke="#4A7FC1" stroke-width="2.5" stroke-linecap="round"/>
      </svg>
      감상평 남기기
    </div>

    <div class="sketch form-card">
      <div class="row">
        <div>
          <label for="grade">학년 <span class="req">*</span></label>
          <select id="grade">
            <option value="">선택</option>
            <option>1</option><option>2</option><option>3</option>
          </select>
        </div>
        <div>
          <label for="classNum">반 <span class="req">*</span></label>
          <select id="classNum">
            <option value="">선택</option>
            <option>1</option><option>2</option><option>3</option>
            <option>4</option><option>5</option><option>6</option>
          </select>
        </div>
        <div>
          <label for="number">번호 <span class="req">*</span></label>
          <select id="number">
            <option value="">선택</option>
            <option>1</option><option>2</option><option>3</option><option>4</option><option>5</option>
            <option>6</option><option>7</option><option>8</option><option>9</option><option>10</option>
            <option>11</option><option>12</option><option>13</option><option>14</option><option>15</option>
            <option>16</option><option>17</option><option>18</option><option>19</option><option>20</option>
            <option>21</option><option>22</option><option>23</option><option>24</option><option>25</option>
            <option>26</option>
          </select>
        </div>
        <div>
          <label for="name">이름 <span class="req">*</span></label>
          <input id="name" type="text" maxlength="20" placeholder="예: 김상정">
        </div>
      </div>

      <label for="comment">감상평 <span class="req">*</span></label>
      <div class="notice">
        <div class="notice-title">📌 감상평을 쓰기 전에 꼭 읽어 주세요!</div>
        <ul>
          <li>비속어, 남을 비하하는 말 등은 적지 않아요.</li>
          <li>정보윤리 포스터 감상과 관련 없는 말은 적지 않아요.</li>
          <li>위 사항을 어길 시 방과 후에 남아 영타 입력 과제를 완벽하게 수행해야 집에 갈 수 있어요.</li>
        </ul>
      </div>
      <textarea id="comment" maxlength="500"
        placeholder="가장 인상 깊었던 포스터는 무엇이었나요? 어떤 메시지가 마음에 남았는지 자유롭게 적어 주세요."></textarea>
      <div class="counter"><span id="charCount">0</span> / 500자</div>

      <div class="submit-line">
        <span class="hint">💬 남긴 감상평은 아래 방명록에 모두에게 공개돼요.</span>
        <button class="submit" id="submitBtn" type="button">감상평 남기기 ✍️</button>
      </div>
    </div>
  </section>

  <!-- 방명록 목록 -->
  <section>
    <div class="sec-title">
      <svg class="wave" width="30" height="14" viewBox="0 0 30 14" aria-hidden="true">
        <path d="M1 8 Q5 1 9 8 T17 8 T25 8" fill="none" stroke="#F6C34C" stroke-width="2.5" stroke-linecap="round"/>
      </svg>
      상정인들의 감상평
      <span class="count-badge" id="countBadge">0개</span>
      <span class="live-badge"><span class="dot"></span>실시간 업데이트 중</span>
    </div>

    <div id="entryArea">
      <div class="loading"><span class="pencil">✏️</span><br>감상평을 불러오는 중...</div>
    </div>
  </section>

  <footer>디지털 세상 속 우리가 지켜야 할 가치, 함께 만들어가요 💙</footer>
</div>

<div id="toast" role="status"></div>

<script type="module">
  /* ═══════════════════════════════════════════════════════════
const firebaseConfig = {
  apiKey: "AIzaSyBDnXsC7sLMOKIz0jIiI3XztxlABOVsrnk",
  authDomain: "sangjeong-guestbook.firebaseapp.com",
  projectId: "sangjeong-guestbook",
  storageBucket: "sangjeong-guestbook.firebasestorage.app",
  messagingSenderId: "150665461590",
  appId: "1:150665461590:web:e986a3242456dd245de0f7"
};
     ═══════════════════════════════════════════════════════════ */
  const firebaseConfig = {
    apiKey: "여기에_붙여넣기",
    authDomain: "여기에_붙여넣기",
    projectId: "여기에_붙여넣기",
    storageBucket: "여기에_붙여넣기",
    messagingSenderId: "여기에_붙여넣기",
    appId: "여기에_붙여넣기"
  };

  import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
  import {
    getFirestore, collection, addDoc, serverTimestamp,
    query, orderBy, limit, onSnapshot
  } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

  const app = initializeApp(firebaseConfig);
  const db = getFirestore(app);
  const COL = "guestbook"; // Firestore 컬렉션 이름

  const $ = (id) => document.getElementById(id);

  // 글자 수 카운터
  $('comment').addEventListener('input', function () {
    $('charCount').textContent = this.value.length;
  });

  function escapeHtml(s) {
    return String(s)
      .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;').replace(/'/g, '&#39;');
  }

  function showToast(msg, type) {
    const t = $('toast');
    t.textContent = msg;
    t.className = 'show ' + (type || 'ok');
    clearTimeout(t._timer);
    t._timer = setTimeout(() => { t.className = ''; }, 3200);
  }

  function formatTime(ts) {
    // serverTimestamp가 아직 확정되지 않은 순간(방금 쓴 글)에는 현재 시각으로 표시
    const d = ts && ts.toDate ? ts.toDate() : new Date();
    const p = (n) => String(n).padStart(2, '0');
    return d.getFullYear() + '.' + p(d.getMonth() + 1) + '.' + p(d.getDate()) +
           ' ' + p(d.getHours()) + ':' + p(d.getMinutes());
  }

  // ── 실시간 목록 (onSnapshot: 다른 기기에서 글이 올라오면 즉시 반영) ──
  let knownIds = new Set();
  let firstLoad = true;

  const q = query(collection(db, COL), orderBy("createdAt", "desc"), limit(200));

  onSnapshot(q, (snapshot) => {
    const entries = [];
    snapshot.forEach((doc) => entries.push({ id: doc.id, ...doc.data() }));

    $('countBadge').textContent = entries.length + '개';

    if (!entries.length) {
      $('entryArea').innerHTML =
        '<div class="empty"><span class="big">📭</span>아직 감상평이 없어요.<br>첫 번째 감상평의 주인공이 되어 주세요!</div>';
      firstLoad = false;
      return;
    }

    let html = '<div class="entries">';
    entries.forEach((e) => {
      const isNew = !firstLoad && !knownIds.has(e.id);
      html +=
        '<article class="note' + (isNew ? ' new' : '') + '">' +
          '<div class="who">' + escapeHtml(e.name) +
            '<span class="tag">' + escapeHtml(e.grade) + '학년 ' +
              escapeHtml(e.classNum) + '반 ' + escapeHtml(e.number) + '번</span>' +
          '</div>' +
          '<p class="comment">' + escapeHtml(e.comment) + '</p>' +
          '<div class="time">🕒 ' + formatTime(e.createdAt) + '</div>' +
        '</article>';
    });
    html += '</div>';
    $('entryArea').innerHTML = html;

    knownIds = new Set(entries.map((e) => e.id));
    firstLoad = false;
  }, (err) => {
    console.error(err);
    $('entryArea').innerHTML =
      '<div class="empty"><span class="big">😢</span>목록을 불러오지 못했어요.<br>' +
      '<span style="font-size:14px">' + escapeHtml(err.message) + '</span></div>';
  });

  // ── 감상평 제출 ────────────────────
  $('submitBtn').addEventListener('click', async () => {
    const entry = {
      grade: $('grade').value,
      classNum: $('classNum').value,
      number: $('number').value,
      name: $('name').value.trim(),
      comment: $('comment').value.trim()
    };

    if (!entry.grade || !entry.classNum) { showToast('학년과 반을 선택해 주세요!', 'err'); return; }
    if (!entry.number) { showToast('번호를 선택해 주세요!', 'err'); return; }
    if (!entry.name)   { showToast('이름을 입력해 주세요!', 'err'); return; }
    if (!entry.comment) { showToast('감상평을 적어 주세요!', 'err'); return; }
    if (entry.comment.length > 500) { showToast('감상평은 500자 이내로 적어 주세요!', 'err'); return; }

    const btn = $('submitBtn');
    btn.disabled = true;
    btn.textContent = '저장 중... ⏳';

    try {
      await addDoc(collection(db, COL), {
        ...entry,
        createdAt: serverTimestamp()
      });
      showToast('감상평이 등록되었어요! 고마워요 💙', 'ok');
      $('number').value = '';
      $('name').value = '';
      $('comment').value = '';
      $('charCount').textContent = '0';
      // 목록은 onSnapshot이 자동으로 갱신해 줍니다 (새로고침 불필요!)
    } catch (err) {
      console.error(err);
      showToast('저장 오류: ' + err.message, 'err');
    } finally {
      btn.disabled = false;
      btn.textContent = '감상평 남기기 ✍️';
    }
  });
</script>
</body>
</html>
