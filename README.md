[NGUYỄN KIM CHI- Tìm hình giống nhau.html - 066300015419.html](https://github.com/user-attachments/files/23215371/NGUY.N.KIM.CHI-.Tim.hinh.gi.ng.nhau.html.-.066300015419.html)
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>Tìm 2 hình giống nhau</title>
<style>
body {
  margin: 0;
  padding: 0;
  font-family: Arial, sans-serif;
  background: #ffe6f0;
  overflow: hidden;
  text-align: center;
  position: relative;
}
h1 {
  margin-top: 20px;
  color: #333;
}
#instructions {
  max-width: 600px;
  margin: 20px auto;
  text-align: left;
  background: linear-gradient(145deg, #ffe6f0, #fff0f5);
  border: 2px solid #f0c0d8;
  padding: 25px 30px;
  border-radius: 15px;
  box-shadow: 0 8px 20px rgba(240, 192, 216, 0.5);
}
#instructions h2 {
  text-align: center;
  font-size: 24px;
  color: #ff3399;
  margin-bottom: 15px;
}
#instructions ul {
  list-style-type: disc;
  padding-left: 25px;
}
#instructions li {
  font-size: 16px;
  line-height: 1.8;
  margin: 8px 0;
  color: #333;
}
button {
  margin: 20px auto;
  padding: 12px 30px;
  font-size: 18px;
  cursor: pointer;
  border: none;
  background: #ffb6c1;
  color: #333;
  border-radius: 8px;
  transition: 0.3s;
}
button:hover {
  background: #ff99aa;
}
#game-container {
  display: flex;
  justify-content: center;
  align-items: flex-start;
  margin-top: 20px;
}
#timer {
  font-size: 24px;
  font-weight: bold;
  color: #333;
  width: 120px;
  text-align: left;
  margin-right: 20px;
}
#game-board {
  display: none;
  grid-gap: 15px;
  perspective: 600px;
  display: grid;
}
.card {
  width: 80px;
  height: 80px;
  border-radius: 12px;
  cursor: pointer;
  user-select: none;
  position: relative;
  transform-style: preserve-3d;
  transition: transform 0.6s;
}
.card-inner {
  position: absolute;
  width: 100%;
  height: 100%;
  border-radius: 12px;
  backface-visibility: hidden;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 40px;
  color: #333;
}
.card-front {
  background: #fff8b0;
  background-image: radial-gradient(circle, #ffb6b6 2px, #ffdab9 2px);
  background-size: 10px 10px;
}
.card-back {
  background: #ffe0f0;
  transform: rotateY(180deg);
}
.card.flipped {
  transform: rotateY(180deg);
}
.card.matched {
  border: 2px solid #ff99aa;
}
#message {
  margin-top: 20px;
  font-size: 18px;
  min-height: 24px;
  color: #333;
}
.bubble {
  position: absolute;
  border-radius: 50%;
  background: rgba(255, 192, 203, 0.5);
  animation: floatUp 12s linear infinite;
  pointer-events: none;
  border: 2px solid rgba(255,192,203,0.3);
}
@keyframes floatUp {
  0% { transform: translateY(100vh) scale(0.7); opacity: 0.6;}
  50% { opacity: 0.8; }
  100% { transform: translateY(-100vh) scale(1); opacity:0;}
}
</style>
</head>
<body>

<h1>Tìm 2 hình giống nhau</h1>

<div id="instructions">
  <h2>🕹️ Cách chơi</h2>
  <ul>
    <li>Màn hình có 12 ô (cấp 1) hoặc 10 ô (cấp 2). Mỗi ô ẩn 1 hình – 2 ô giống nhau.</li>
    <li>Bạn chọn 2 ô mỗi lượt để mở.</li>
    <li>Nếu giống nhau → giữ mở, + điểm</li>
    <li>Nếu không → đóng lại.</li>
    <li>Mục tiêu: mở hết các cặp để hoàn thành cấp độ.</li>
  </ul>
</div>

<button id="start-btn">Bắt đầu chơi</button>

<div id="game-container">
  <div id="timer">01:10</div>
  <div id="game-board"></div>
</div>

<div id="message"></div>
<audio id="win-sound" src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_6e528cba18.mp3?filename=ting-39885.mp3"></audio>

<script>
let level = 1;
let symbolsLevel1 = ['🐱','🐶','🐻','🐔','🦁','🐯']; 
let symbolsLevel2 = ['🌳','🏠','⭐','🌙','🌻']; 
let cards = [];
let firstCard = null, secondCard = null;
let lockBoard = false;
let matches = 0;
let timerInterval;
let timeLeft = 70;

const startBtn = document.getElementById('start-btn');
const gameBoard = document.getElementById('game-board');
const instructions = document.getElementById('instructions');
const message = document.getElementById('message');
const timerDisplay = document.getElementById('timer');
const winSound = document.getElementById('win-sound');

function shuffle(array) {
  for(let i=array.length-1;i>0;i--){
    const j=Math.floor(Math.random()*(i+1));
    [array[i],array[j]]=[array[j],array[i]];
  }
}

function createBubbles(count=30){
  for(let i=0;i<count;i++){
    const bubble = document.createElement('div');
    bubble.classList.add('bubble');
    bubble.style.width = bubble.style.height = `${Math.random()*50+20}px`;
    bubble.style.left = `${Math.random()*100}vw`;
    bubble.style.animationDuration = `${Math.random()*8+5}s`;
    bubble.style.animationDelay = `${Math.random()*5}s`;
    document.body.appendChild(bubble);
  }
}

function createBoard(){
  gameBoard.innerHTML='';
  if(level===1){
    cards=[...symbolsLevel1,...symbolsLevel1];
    gameBoard.style.gridTemplateColumns='repeat(4,80px)';
    timeLeft=70;
  } else {
    cards=[...symbolsLevel2,...symbolsLevel2];
    gameBoard.style.gridTemplateColumns='repeat(5,80px)';
    timeLeft=40;
  }
  shuffle(cards);
  cards.forEach((symbol,index)=>{
    const card=document.createElement('div');
    card.classList.add('card');
    card.dataset.symbol=symbol;
    card.dataset.index=index;

    const front=document.createElement('div');
    front.classList.add('card-inner','card-front');
    front.textContent=''; // KHÔNG hiển thị hình

    const back=document.createElement('div');
    back.classList.add('card-inner','card-back');
    back.textContent=symbol; // chỉ lật mới thấy

    card.appendChild(front);
    card.appendChild(back);

    card.addEventListener('click',flipCard);
    gameBoard.appendChild(card);
  });
  updateTimer();
  startTimer();
}

function updateTimer(){
  let minutes = Math.floor(timeLeft / 60);
  let seconds = timeLeft % 60;
  timerDisplay.textContent = `${minutes.toString().padStart(2,'0')}:${seconds.toString().padStart(2,'0')}`;
}

function startTimer(){
  clearInterval(timerInterval);
  timerInterval = setInterval(()=>{
    timeLeft--;
    updateTimer();
    if(timeLeft<=0){
      clearInterval(timerInterval);
      message.textContent='⏰ Hết giờ! Thử lại cấp độ này.';
      resetLevel();
    }
  },1000);
}

function resetLevel(){
  matches=0;
  firstCard=null;
  secondCard=null;
  lockBoard=false;
  createBoard();
  message.textContent='';
}

function flipCard(){
  if(lockBoard) return;
  if(this===firstCard) return;
  if(this.classList.contains('matched')) return;

  this.classList.add('flipped');

  if(!firstCard){
    firstCard=this;
    return;
  }
  secondCard=this;
  lockBoard=true;

  if(firstCard.dataset.symbol===secondCard.dataset.symbol){
    firstCard.classList.add('matched');
    secondCard.classList.add('matched');
    matches++;
    resetTurn();
    if(level===1 && matches===symbolsLevel1.length){
      message.innerHTML='🎉 Chúc mừng bạn đã xuất sắc lật đổ 12 tấm hình! <br><button id="next-level">Tiếp tục cấp độ 2</button>';
      winSound.play();
      clearInterval(timerInterval);
      document.getElementById('next-level').addEventListener('click',()=>{
        level=2;
        matches=0;
        message.textContent='';
        createBoard();
      });
    } else if(level===2 && matches===symbolsLevel2.length){
      message.textContent='🎉 Chúc mừng bạn đã chinh phục, hẹn gặp lại bạn trong chương trình khác!';
      winSound.play();
      clearInterval(timerInterval);
    }
  } else {
    setTimeout(()=>{
      firstCard.classList.remove('flipped');
      secondCard.classList.remove('flipped');
      resetTurn();
      message.textContent='Không khớp! Thử lại.';
    },1000);
  }
}

function resetTurn(){
  [firstCard,secondCard]=[null,null];
  lockBoard=false;
}

startBtn.addEventListener('click',()=>{
  instructions.style.display='none';
  startBtn.style.display='none';
  gameBoard.style.display='grid';
  createBoard();
  createBubbles(30);
});
</script>

</body>
</html>
