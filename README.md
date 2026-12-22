<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>おでかけナビ</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #e8ede9;
  color: #453522;
  font-family: "Helvetica Neue", sans-serif;
}

.app {
  max-width: 430px;
  min-height: 100dvh;
  margin: auto;
  padding: 22px 16px 100px;
}

.page {
  display: none;
}

.page.active {
  display: block;
}

h2 {
  font-size: 17px;
  margin-bottom: 20px;
}

.card {
  background: #fffdf8;
  padding: 20px;
  border-radius: 14px;
  margin-bottom: 15px;
}

.logo {
  color: #bd7956;
  font-size: 11px;
  letter-spacing: 2px;
}

.calendar-date {
  font-size: 23px;
  font-weight: bold;
  margin: 15px 0;
}

label {
  display: block;
  font-size: 13px;
  font-weight: bold;
  margin: 16px 0 6px;
}

input, textarea, select {
  width: 100%;
  padding: 13px;
  border: 1px solid #e5e5dd;
  border-radius: 10px;
  background: #fafbf9;
  font-size: 15px;
}

textarea {
  min-height: 65px;
}

button {
  cursor: pointer;
}

.save {
  background: #a3402d;
  color: white;
  border: none;
  border-radius: 9px;
  padding: 12px 20px;
}

.primary {
  width: 100%;
  padding: 14px;
  border: none;
  border-radius: 12px;
  background: #a3402d;
  color: white;
  font-size: 15px;
  margin-top: 15px;
}

.secondary {
  width: 100%;
  padding: 13px;
  border: 1px solid #b4a58d;
  border-radius: 12px;
  background: #f6f0e6;
  color: #453522;
  margin-top: 10px;
}

.row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* ホーム */
.home-card {
  background: #f2eadb;
  border: 1px solid #b9aa90;
  border-radius: 8px;
  padding: 25px 16px;
  text-align: center;
  margin: 55px 12px 16px;
  box-shadow: 0 3px 5px #0002;
}

.home-card h1 {
  font-size: 23px;
  margin: 12px 0;
}

.small {
  font-size: 12px;
  color: #715d45;
}

.big {
  font-size: 27px;
  font-weight: bold;
}

.line {
  height: 1px;
  background: #ded3c0;
  margin: 18px 0;
}

.plan-info {
  display: flex;
  justify-content: space-around;
  gap: 8px;
}

.plan-info > div {
  flex: 1;
}

.status {
  background: #fffdf8;
  border-radius: 12px;
  padding: 17px;
  margin-top: 15px;
  line-height: 1.8;
  white-space: pre-line;
}

.item {
  border-bottom: 1px solid #ddd;
  padding: 12px 0;
  font-size: 14px;
}

.delete {
  background: #eee2dc;
  color: #a3402d;
  border: none;
  border-radius: 8px;
  padding: 7px 12px;
  margin-top: 8px;
}

/* 下部メニュー */
.nav {
  position: fixed;
  bottom: 12px;
  left: 50%;
  transform: translateX(-50%);
  width: min(390px, calc(100% - 30px));
  background: #f0ece5;
  border: 1px solid #aaa295;
  border-radius: 40px;
  display: flex;
  justify-content: space-around;
  padding: 8px;
  z-index: 10;
}

.nav button {
  background: none;
  border: none;
  padding: 8px 15px;
  border-radius: 25px;
  color: #6e6352;
  font-size: 11px;
}

.nav button.active {
  background: white;
  color: #453522;
}
</style>
</head>

<body>

<div class="app">

<!-- ホーム画面 -->
<section id="home" class="page active">

  <div class="home-card">
    <div class="small">今日の次の予定</div>

    <p id="homeDate">予定なし</p>

    <h1 id="homeTitle">予定がありません</h1>

    <div class="line"></div>

    <div class="plan-info">
      <div>
        <div class="small">到着予定</div>
        <div id="homeArrival" class="big">--:--</div>
      </div>

      <div>
        <div class="small">目的地まであと</div>
        <div id="homeDistance" class="big">-- km</div>
      </div>
    </div>

    <p id="homeMessage" class="small"></p>
  </div>

  <div class="card">
    <div class="small" style="text-align:center">
      現在のステータス
    </div>

    <div class="line"></div>

    <p id="homeStatus">
      予定を登録してください。
    </p>

    <button class="primary"
      onclick="showPage('route')">
      ルートを確認
    </button>
  </div>

</section>


<!-- 予定画面 -->
<section id="schedule" class="page">

  <div class="card">

    <div class="logo">CALENDAR</div>
    <div class="calendar-date" id="calendarLabel"></div>

    <div class="line"></div>

    <form id="eventForm">

      <div class="row">
        <h2>予定の編集</h2>
        <button type="submit" class="save">
          保存
        </button>
      </div>

      <label>タイトル</label>
      <input id="title"
        placeholder="予定のタイトルを入力"
        required>

      <label>日付</label>
      <input id="date" type="date" required>

      <label>開始時刻</label>
      <input id="time" type="time" required>

      <label>目的地</label>
      <input id="place"
        placeholder="例：金沢駅"
        required>

      <label>移動手段</label>
      <select id="mode">
        <option value="walking">徒歩</option>
        <option value="bicycling">自転車</option>
        <option value="driving">自動車</option>
      </select>

      <label>想定移動時間（分）</label>
      <input id="minutes" type="number"
        value="20" min="1" max="1440" required>

      <label>余裕時間（分）</label>
      <input id="buffer" type="number"
        value="10" min="0" max="180" required>

      <label>メモ</label>
      <textarea id="memo"
        placeholder="メモを入力"></textarea>

    </form>
  </div>

  <div class="card">
    <h2>登録済みの予定</h2>
    <div id="eventList"></div>
  </div>

</section>


<!-- ルート画面 -->
<section id="route" class="page">

  <div class="card">

    <div class="logo">NAVIGATION</div>
    <h2>GPSナビ</h2>

    <label>ナビする予定</label>
    <select id="routeEvent"></select>

    <button class="secondary" id="gpsButton">
      📍 現在地を取得
    </button>

    <div id="gpsStatus" class="status">
      GPS未取得
    </div>

  </div>

  <div class="card">

    <h2>目的地までの案内</h2>

    <div id="routeInfo" class="status">
      予定を選択してください。
    </div>

    <button class="primary" id="navigateButton">
      Googleマップでナビ開始
    </button>

    <button class="secondary" id="stopButton">
      GPS更新を停止
    </button>

  </div>

</section>

</div>


<!-- 下部メニュー -->
<div class="nav">

  <button class="active" data-page="home"
    onclick="showPage('home')">
    🏠<br>ホーム
  </button>

  <button data-page="schedule"
    onclick="showPage('schedule')">
    🗓️<br>予定
  </button>

  <button data-page="route"
    onclick="showPage('route')">
    🚲<br>ルート
  </button>

</div>


<script>

// ======================
// 共通処理
// ======================

const $ = id => document.getElementById(id);

const KEY = "odekake_navigation_events";

let events = [];

try {
  const saved = JSON.parse(
    localStorage.getItem(KEY) || "[]"
  );
  if (Array.isArray(saved)) events = saved;
} catch (e) {
  console.error(e);
}

let position = null;
let watchId = null;

function showPage(name) {

  document.querySelectorAll(".page")
    .forEach(el => el.classList.remove("active"));

  $(name).classList.add("active");

  document.querySelectorAll(".nav button")
    .forEach(button => {
      button.classList.toggle(
        "active",
        button.dataset.page === name
      );
    });

  updateAll();
}

function saveEvents() {
  try {
    localStorage.setItem(KEY, JSON.stringify(events));
    return true;
  } catch (e) {
    alert("保存できませんでした");
    return false;
  }
}

function formatTime(date) {
  return date.toLocaleString("ja-JP", {
    month: "numeric",
    day: "numeric",
    hour: "2-digit",
    minute: "2-digit"
  });
}

function eventDate(event) {
  return new Date(event.date + "T" + event.time);
}

function getNextEvent() {
  const now = Date.now();

  return events
    .filter(e => eventDate(e).getTime() >= now)
    .sort((a,b) => eventDate(a) - eventDate(b))[0];
}

// ======================
// 画面初期化
// ======================

const today = new Date();

const year = today.getFullYear();
const month = String(today.getMonth() + 1).padStart(2, "0");
const day = String(today.getDate()).padStart(2, "0");

$("date").value = `${year}-${month}-${day}`;
$("time").value = "10:00";

$("calendarLabel").textContent =
  `${year}年 ${Number(month)}月`;

$("date").addEventListener("change", () => {
  const d = new Date($("date").value + "T00:00");
  if (!Number.isNaN(d.getTime())) {
    $("calendarLabel").textContent =
      `${d.getFullYear()}年 ${d.getMonth() + 1}月`;
  }
});

// ======================
// 予定登録
// ======================

$("eventForm").addEventListener("submit", e => {

  e.preventDefault();

  const title = $("title").value.trim();
  const date = $("date").value;
  const time = $("time").value;
  const place = $("place").value.trim();
  const mode = $("mode").value;
  const minutes = Number($("minutes").value);
  const buffer = Number($("buffer").value);
  const memo = $("memo").value;

  if (!title || !date || !time || !place ||
      !Number.isFinite(minutes) ||
      !Number.isFinite(buffer) ||
      minutes < 1 || minutes > 1440 ||
      buffer < 0 || buffer > 180) {
    alert("入力内容を確認してください");
    return;
  }

  const item = {
    id: Date.now().toString() + Math.random(),
    title, date, time, place,
    mode, minutes, buffer, memo
  };

  events.push(item);
  events.sort((a,b) => eventDate(a) - eventDate(b));

  if (!saveEvents()) {
    events = events.filter(e => e.id !== item.id);
    return;
  }

  $("title").value = "";
  $("place").value = "";
  $("memo").value = "";

  updateAll();

  alert("予定を保存しました");
});

// ======================
// 予定一覧
// ======================

function renderEvents() {

  const list = $("eventList");
  list.innerHTML = "";

  if (events.length === 0) {
    list.textContent = "登録された予定はありません。";
    return;
  }

  events.forEach(event => {

    const div = document.createElement("div");
    div.className = "item";

    const text = document.createElement("div");
    text.textContent =
      `${event.date} ${event.time}　${event.title} / ${event.place}`;

    const button = document.createElement("button");
    button.className = "delete";
    button.textContent = "削除";

    button.onclick = () => {
      if (!confirm("この予定を削除しますか？")) return;

      const old = [...events];
      events = events.filter(e => e.id !== event.id);

      if (!saveEvents()) {
        events = old;
        return;
      }

      updateAll();
    };

    div.append(text, button);
    list.appendChild(div);
  });
}

// ======================
// ホーム画面
// ======================

function updateHome() {

  const event = getNextEvent();

  if (!event) {

    $("homeDate").textContent = "予定なし";
    $("homeTitle").textContent = "予定がありません";
    $("homeArrival").textContent = "--:--";
    $("homeDistance").textContent = "-- km";
    $("homeMessage").textContent = "";

    $("homeStatus").textContent =
      "予定画面から新しい予定を登録してください。";

    return;
  }

  const start = eventDate(event);

  const departure = new Date(
    start.getTime() -
    (event.minutes + event.buffer) * 60000
  );

  const estimatedArrival = new Date(
    Date.now() + event.minutes * 60000
  );

  const remaining = Math.ceil(
    (departure.getTime() - Date.now()) / 60000
  );

  $("homeDate").textContent = event.date;
  $("homeTitle").textContent = event.title;

  $("homeArrival").textContent =
    estimatedArrival.toLocaleTimeString("ja-JP", {
      hour: "2-digit",
      minute: "2-digit"
    });

  $("homeMessage").textContent =
    "入力した移動時間による到着予想";

  $("homeDistance").textContent = "-- km";

  let message =
    `時速：未取得　カロリー：未計算\n` +
    `一時停止場所：未設定\n\n` +
    `目的地：${event.place}\n` +
    `予定開始：${formatTime(start)}\n` +
    `推奨出発：${formatTime(departure)}\n`;

  if (remaining > 0) {
    message += `出発まであと${remaining}分です。`;
  } else {
    message += "出発推奨時刻を過ぎています。";
  }

  $("homeStatus").textContent = message;
}

// ======================
// GPS
// ======================

$("gpsButton").addEventListener("click", () => {

  if (!navigator.geolocation) {
    $("gpsStatus").textContent =
      "位置情報に対応していません。";
    return;
  }

  if (watchId !== null) {
    navigator.geolocation.clearWatch(watchId);
  }

  $("gpsStatus").textContent =
    "現在地を取得中...";

  watchId = navigator.geolocation.watchPosition(

    p => {

      position = {
        lat: p.coords.latitude,
        lon: p.coords.longitude,
        accuracy: p.coords.accuracy,
        speed: p.coords.speed
      };

      const speed =
        position.speed !== null &&
        position.speed >= 0
        ? (position.speed * 3.6).toFixed(1) + "km/h"
        : "取得不可";

      $("gpsStatus").textContent =
        `緯度：${position.lat.toFixed(6)}\n` +
        `経度：${position.lon.toFixed(6)}\n` +
        `誤差：約${Math.round(position.accuracy)}m\n` +
        `速度：${speed}`;

      updateRoute();
    },

    error => {
      $("gpsStatus").textContent =
        "位置情報を取得できませんでした。";
    },

    {
      enableHighAccuracy: true,
      maximumAge: 0,
      timeout: 15000
    }
  );
});

$("stopButton").addEventListener("click", () => {

  if (watchId !== null) {
    navigator.geolocation.clearWatch(watchId);
    watchId = null;
  }

  $("gpsStatus").textContent =
    "GPS更新を停止しました。";
});

// ======================
// ルート画面
// ======================

function updateRouteOptions() {

  const select = $("routeEvent");
  const previous = select.value;

  select.innerHTML = "";

  const upcoming = events.filter(e =>
    eventDate(e).getTime() >= Date.now()
  );

  upcoming.forEach(e => {

    const option = document.createElement("option");

    option.value = e.id;
    option.textContent =
      `${e.date} ${e.time} ${e.title}`;

    select.appendChild(option);
  });

  if (upcoming.some(e => e.id === previous)) {
    select.value = previous;
  }

  updateRoute();
}

$("routeEvent").addEventListener(
  "change", updateRoute
);

function updateRoute() {

  const event = events.find(e =>
    e.id === $("routeEvent").value
  );

  if (!event) {
    $("routeInfo").textContent =
      "ナビする予定がありません。";
    return;
  }

  const now = new Date();
  const start = eventDate(event);

  const arrival = new Date(
    now.getTime() + event.minutes * 60000
  );

  const departure = new Date(
    start.getTime() -
    (event.minutes + event.buffer) * 60000
  );

  let message =
    `目的地：${event.place}\n` +
    `予定開始：${formatTime(start)}\n` +
    `推定移動時間：${event.minutes}分\n` +
    `推奨出発：${formatTime(departure)}\n` +
    `今出発した場合：${formatTime(arrival)}到着\n\n`;

  if (arrival > start) {
    message += "⚠ 予定に遅れる可能性があります。";
  } else if (now > departure) {
    message += "⚠ 出発推奨時刻を過ぎています。";
  } else {
    message += "予定に間に合う見込みです。";
  }

  message +=
    "\n※入力した移動時間による概算です。";

  $("routeInfo").textContent = message;
}

// ======================
// Googleマップ
// ======================

$("navigateButton").addEventListener("click", () => {

  const event = events.find(e =>
    e.id === $("routeEvent").value
  );

  if (!event) {
    alert("先に予定を登録してください。");
    return;
  }

  if (!position) {
    alert("先にGPSを取得してください。");
    return;
  }

  const params = new URLSearchParams({
    api: "1",
    origin: `${position.lat},${position.lon}`,
    destination: event.place,
    travelmode: event.mode
  });

  window.location.href =
    "https://www.google.com/maps/dir/?" +
    params.toString();
});

// ======================
// 全体更新
// ======================

function updateAll() {
  renderEvents();
  updateHome();
  updateRouteOptions();
}

updateAll();

setInterval(() => {
  updateHome();
  updateRouteOptions();
}, 30000);

</script>

</body>
</html>
