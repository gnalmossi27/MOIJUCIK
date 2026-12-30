
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MOJUSIK - 모의주식</title>
<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f2f5fa;
  color: #263449;
}

header {
  background: #173d70;
  color: white;
  padding: 25px 20px;
  text-align: center;
}

header h1 { margin: 0; font-size: 32px; }
header p { margin-bottom: 0; }

main {
  max-width: 440px;
  margin: 50px auto;
  padding: 20px;
}

.panel {
  background: white;
  padding: 25px;
  border-radius: 16px;
  box-shadow: 0 4px 15px #00000010;
}

input {
  width: 100%;
  padding: 14px;
  border: 1px solid #ccd4df;
  border-radius: 9px;
  font-size: 16px;
  margin: 12px 0;
}

button {
  width: 100%;
  border: none;
  padding: 15px;
  border-radius: 9px;
  background: #2465b5;
  color: white;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
}

button:disabled {
  background: #9baabe;
  cursor: wait;
}

.info {
  color: #64748b;
  font-size: 13px;
  text-align: center;
  margin-top: 18px;
}

#message {
  margin-top: 15px;
  font-size: 14px;
  color: #d04444;
  text-align: center;
}

#game {
  display: none;
  text-align: center;
}

.asset {
  background: #edf4ff;
  padding: 20px;
  border-radius: 12px;
  margin: 20px 0;
}

.asset strong {
  display: block;
  font-size: 25px;
  color: #2465b5;
  margin-top: 8px;
}
</style>
</head>

<body>

<header>
  <h1>MOJUSIK</h1>
  <p>나만의 투자 전략으로 1위를 차지하라!</p>
</header>

<main>
  <section class="panel" id="login">
    <h2>게임 입장</h2>
    <p>사용할 닉네임을 입력하세요.</p>

    <input id="nickname" maxlength="12"
      placeholder="닉네임 입력 (최대 12자)">

    <button id="startBtn" disabled>게임 시작하기</button>
    <div id="message">로그인 준비 중...</div>

    <div class="info">
      초기 자금 10,000,000원<br>
      가상 주식 모의 투자 게임
    </div>
  </section>

  <section class="panel" id="game">
    <h2>게임 입장 완료!</h2>
    <p id="welcome"></p>

    <div class="asset">
      내 보유 현금
      <strong id="cash">10,000,000원</strong>
    </div>

    <p>MOJUSIK에 오신 것을 환영합니다.</p>
    <p class="info">주식 거래 화면은 다음 단계에서 추가할 예정입니다.</p>
  </section>
</main>

<script type="module">
import { initializeApp } from
  "https://www.gstatic.com/firebasejs/11.0.2/firebase-app.js";

import {
  getAuth,
  signInAnonymously
} from
  "https://www.gstatic.com/firebasejs/11.0.2/firebase-auth.js";

import {
  getFirestore,
  doc,
  getDoc,
  setDoc,
  runTransaction,
  serverTimestamp
} from
  "https://www.gstatic.com/firebasejs/11.0.2/firebase-firestore.js";

// Firebase 설정값을 본인의 값으로 교체하세요.
const firebaseConfig = {
  apiKey: "AIzaSyAU4LUnpMBm3BVLmbaurnLv78KgJPu3NWw",
  authDomain: "shw-dobak.firebaseapp.com",
  projectId: "shw-dobak",
  storageBucket: "shw-dobak.firebasestorage.app",
  messagingSenderId: "595982448293",
  appId: "1:595982448293:web:d22b0f7ead271b4e077f4c"
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);

const nicknameInput = document.getElementById("nickname");
const startBtn = document.getElementById("startBtn");
const message = document.getElementById("message");

let currentUser = null;

function showMessage(text, error = true) {
  message.textContent = text;
  message.style.color = error ? "#d04444" : "#16834a";
}

async function login() {
  try {
    const result = await signInAnonymously(auth);
    currentUser = result.user;

    const userRef = doc(db, "mojusik_users", currentUser.uid);
    const userSnap = await getDoc(userRef);

    if (userSnap.exists()) {
      nicknameInput.value = userSnap.data().nickname || "";
    }

    startBtn.disabled = false;
    showMessage("로그인 완료! 닉네임을 입력하세요.", false);

  } catch (error) {
    console.error(error);
    showMessage("로그인 실패: " + error.message);
  }
}

startBtn.addEventListener("click", async () => {
  if (!currentUser) {
    showMessage("로그인 중입니다.");
    return;
  }

  const nickname = nicknameInput.value.trim();

  if (!nickname) {
    showMessage("닉네임을 입력해 주세요.");
    return;
  }

  if (nickname.length > 12) {
    showMessage("닉네임은 12자 이하로 입력해 주세요.");
    return;
  }

  startBtn.disabled = true;
  showMessage("게임 입장 중...", false);

  try {
    const userRef = doc(db, "mojusik_users", currentUser.uid);

    await runTransaction(db, async (transaction) => {
      const snapshot = await transaction.get(userRef);

      if (snapshot.exists()) {
        transaction.update(userRef, {
          nickname: nickname
        });
      } else {
        transaction.set(userRef, {
          nickname: nickname,
          cash: 10000000,
          totalAsset: 10000000,
          createdAt: serverTimestamp()
        });
      }
    });

    const updated = await getDoc(userRef);
    const userData = updated.data();

    document.getElementById("login").style.display = "none";
    document.getElementById("game").style.display = "block";
    document.getElementById("welcome").textContent =
      nickname + "님, 환영합니다!";

    document.getElementById("cash").textContent =
      Number(userData.cash).toLocaleString("ko-KR") + "원";

  } catch (error) {
    console.error(error);
    showMessage("게임 입장 실패: " + error.message);
    startBtn.disabled = false;
  }
});

login();
</script>

</body>
</html>
