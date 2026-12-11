<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
  * {
    box-sizing: border-box;
    user-select: none; /* 더블클릭 시 텍스트 드래그 방지 */
  }
  body {
    margin: 0;
    padding: 0;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    background-color: transparent; /* 노션 배경색에 자연스럽게 어우러짐 */
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  }
  .counter-container {
    display: flex;
    align-items: center;
    gap: 16px;
  }
  button {
    width: 34px;
    height: 34px;
    border: none;
    border-radius: 6px;
    background-color: #f1f1f0;
    color: #787774;
    font-size: 20px;
    font-weight: 400;
    cursor: pointer;
    display: flex;
    justify-content: center;
    align-items: center;
    transition: background-color 0.15s ease, transform 0.05s ease;
  }
  button:hover {
    background-color: #e3e3e1;
  }
  button:active {
    transform: scale(0.94);
  }
  /* 0일 때 마이너스 버튼 살짝 흐리게 표시 */
  button:disabled {
    opacity: 0.45;
    cursor: default;
  }
  button:disabled:hover {
    background-color: #f1f1f0;
  }
  #count {
    font-size: 22px;
    font-weight: 600;
    color: #37352f;
    min-width: 28px;
    text-align: center;
  }
</style>
</head>
<body>

<div class="counter-container">
  <button id="minus" aria-label="감소">−</button>
  <span id="count">0</span>
  <button id="plus" aria-label="증가">+</button>
</div>

<script>
  const countEl = document.getElementById('count');
  const minusBtn = document.getElementById('minus');
  const plusBtn = document.getElementById('plus');

  // 브라우저에 저장된 기존 숫자 불러오기 (없으면 0)
  let count = parseInt(localStorage.getItem('notion_counter_val')) || 0;

  function updateDisplay() {
    countEl.textContent = count;
    // 0 이하로 내려가지 않도록 버튼 비활성화 처리
    minusBtn.disabled = (count <= 0);
    localStorage.setItem('notion_counter_val', count);
  }

  plusBtn.addEventListener('click', () => {
    count++;
    updateDisplay();
  });

  minusBtn.addEventListener('click', () => {
    if (count > 0) {
      count--;
      updateDisplay();
    }
  });

  // 초기 화면 세팅
  updateDisplay();
</script>

</body>
</html>
