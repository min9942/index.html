<!DOCTYPE html>
<html lang="ja">

<head>
<meta charset="UTF-8">

<meta name="viewport"
content="width=device-width, initial-scale=1.0">

<title>GPSナビアプリ</title>

<style>

* {
    box-sizing: border-box;
}

body {
    font-family: sans-serif;
    background: #f2f6fc;
    margin: 0;
    padding: 20px;
    color: #243247;
}

.container {
    max-width: 500px;
    margin: auto;
}

h1 {
    text-align: center;
    color: #2670c9;
}

.card {
    background: white;
    padding: 20px;
    border-radius: 14px;
    margin-bottom: 20px;
    box-shadow: 0 2px 8px #00000012;
}

label {
    display: block;
    margin-top: 15px;
    font-weight: bold;
}

input, select {
    width: 100%;
    padding: 12px;
    margin-top: 8px;
    border: 1px solid #ccd5e0;
    border-radius: 8px;
    font-size: 16px;
}

button {
    width: 100%;
    padding: 14px;
    margin-top: 15px;
    background: #2670c9;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 16px;
    cursor: pointer;
}

button:disabled {
    opacity: 0.5;
}

.stop {
    background: #707b8a;
}

.status {
    background: #e8f3ff;
    border-radius: 10px;
    padding: 15px;
    margin-top: 15px;
    line-height: 1.8;
    white-space: pre-line;
}

.warning {
    background: #fff0da;
    color: #8b4700;
}

.danger {
    background: #ffe4e4;
    color: #9e2020;
}

small {
    color: #65758a;
}

</style>
</head>

<body>

<div class="container">

<h1>📍 GPSナビアプリ</h1>

<div class="card">

<h2>現在地</h2>

<button id="gpsButton">
GPS取得・更新開始
</button>

<div id="gpsStatus" class="status">
現在地はまだ取得していません。
</div>

<button id="stopGps" class="stop">
GPS更新を停止
</button>

</div>

<div class="card">

<h2>目的地の設定</h2>

<label for="destination">目的地</label>

<input type="text" id="destination"
placeholder="例：金沢駅">

<label for="mode">移動手段</label>

<select id="mode">
<option value="walking">徒歩</option>
<option value="bicycling">自転車</option>
<option value="driving">自動車</option>
</select>

<label for="arrivalTime">到着したい日時</label>

<input type="datetime-local" id="arrivalTime">

<label for="travelMinutes">予想移動時間（分）</label>

<input type="number" id="travelMinutes"
value="20" min="1" max="1440">

<small>
移動時間はGoogleマップなどで確認して入力してください。
</small>

<label for="buffer">余裕時間（分）</label>

<input type="number" id="buffer"
value="10" min="0" max="180">

<button id="calculateButton">
到着予定時刻を計算
</button>

<div id="result" class="status">
ここに計算結果を表示します。
</div>

<button id="navigationButton">
Googleマップでナビ開始
</button>

</div>

</div>

<script>

// ========================
// GPS関連
// ========================

let currentPosition = null;
let watchId = null;

const gpsStatus =
    document.getElementById("gpsStatus");

document.getElementById("gpsButton")
.addEventListener("click", startGPS);

function startGPS() {

    if (!navigator.geolocation) {
        gpsStatus.textContent =
            "位置情報に対応していません。";
        return;
    }

    if (watchId !== null) {
        navigator.geolocation.clearWatch(watchId);
    }

    gpsStatus.textContent =
        "現在地を取得しています...";

    watchId = navigator.geolocation.watchPosition(

        function(position) {

            currentPosition = {
                lat: position.coords.latitude,
                lon: position.coords.longitude,
                accuracy: position.coords.accuracy
            };

            gpsStatus.textContent =
                "緯度：" +
                currentPosition.lat.toFixed(6) + "\n" +
                "経度：" +
                currentPosition.lon.toFixed(6) + "\n" +
                "誤差：約" +
                Math.round(currentPosition.accuracy) + "m";

        },

        function(error) {

            gpsStatus.textContent =
                "GPSを取得できませんでした。" +
                "位置情報の利用許可を確認してください。";

        },

        {
            enableHighAccuracy: true,
            maximumAge: 0,
            timeout: 15000
        }
    );
}

document.getElementById("stopGps")
.addEventListener("click", function() {

    if (watchId !== null) {
        navigator.geolocation.clearWatch(watchId);

        watchId = null;
    }

    gpsStatus.textContent =
        "GPS更新を停止しました。";
});

// ========================
// 時刻の計算
// ========================

function formatDate(date) {

    return date.toLocaleString("ja-JP", {
        month: "numeric",
        day: "numeric",
        hour: "2-digit",
        minute: "2-digit"
    });
}

function calculateArrival() {

    const destination =
        document.getElementById("destination")
        .value.trim();

    const arrivalInput =
        document.getElementById("arrivalTime").value;

    const travelMinutes =
        Number(document.getElementById("travelMinutes").value);

    const buffer =
        Number(document.getElementById("buffer").value);

    const result =
        document.getElementById("result");

    if (!destination || !arrivalInput ||
        !Number.isFinite(travelMinutes) ||
        !Number.isFinite(buffer) ||
        travelMinutes < 1 || travelMinutes > 1440 ||
        buffer < 0 || buffer > 180) {

        result.textContent =
            "すべての項目を正しく入力してください。";

        return;
    }

    const target = new Date(arrivalInput);

    if (Number.isNaN(target.getTime())) {
        result.textContent = "日時が正しくありません。";
        return;
    }

    const now = new Date();

    const estimatedArrival = new Date(
        now.getTime() + travelMinutes * 60000
    );

    const departureTime = new Date(
        target.getTime() -
        (travelMinutes + buffer) * 60000
    );

    const remainingMinutes = Math.ceil(
        (departureTime.getTime() -
        now.getTime()) / 60000
    );

    result.className = "status";

    let message =
        "目的地：" + destination + "\n" +
        "到着希望：" + formatDate(target) + "\n" +
        "予想移動時間：" + travelMinutes + "分\n" +
        "推奨出発：" + formatDate(departureTime) + "\n" +
        "今出発した場合の到着予想：" +
        formatDate(estimatedArrival) + "\n\n";

    if (estimatedArrival > target) {

        message +=
            "⚠ 予定の時刻に遅れる可能性があります。";

        result.classList.add("danger");

    } else if (remainingMinutes <= 0) {

        message +=
            "⚠ 推奨出発時刻を過ぎています。";

        result.classList.add("warning");

    } else {

        message +=
            "出発まであと" +
            remainingMinutes + "分です。";
    }

    message += "\n※入力した移動時間による概算です。";

    result.textContent = message;
}

document.getElementById("calculateButton")
.addEventListener("click", calculateArrival);

// ========================
// Googleマップ連携
// ========================

document.getElementById("navigationButton")
.addEventListener("click", function() {

    const destination =
        document.getElementById("destination")
        .value.trim();

    const mode =
        document.getElementById("mode").value;

    if (!destination) {
        alert("目的地を入力してください。");
        return;
    }

    if (!currentPosition) {
        alert("先にGPSで現在地を取得してください。");
        return;
    }

    const params = new URLSearchParams({
        api: "1",
        origin:
            currentPosition.lat + "," +
            currentPosition.lon,
        destination: destination,
        travelmode: mode
    });

    const url =
        "https://www.google.com/maps/dir/?" +
        params.toString();

    window.location.href = url;

});

// ========================
// 初期日時
// ========================

const now = new Date();

const localDate = new Date(
    now.getTime() -
    now.getTimezoneOffset() * 60000
);

document.getElementById("arrivalTime").value =
    localDate.toISOString().slice(0, 16);

// ========================
// リアルタイム時刻更新
// ========================

setInterval(function() {

    const destination =
        document.getElementById("destination").value;

    const arrivalTime =
        document.getElementById("arrivalTime").value;

    if (destination && arrivalTime) {
        calculateArrival();
    }

}, 30000);

</script>

</body>
</html>
