# my-kakeibo

<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#2563eb">
  <title>My 家計簿</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 20px;
      font-family: sans-serif;
      background: #f3f5f8;
      color: #222;
    }
    h1 { font-size: 25px; }
    .card {
      background: white;
      padding: 18px;
      border-radius: 14px;
      margin-bottom: 16px;
    }
    input, select, button {
      width: 100%;
      padding: 13px;
      margin: 6px 0;
      border: 1px solid #ddd;
      border-radius: 8px;
      font-size: 16px;
    }
    button {
      background: #2563eb;
      color: white;
      border: none;
      font-weight: bold;
    }
    .total { font-size: 28px; font-weight: bold; }
    .item {
      padding: 12px 0;
      border-bottom: 1px solid #eee;
    }
    .delete {
      background: #dc2626;
      margin-top: 6px;
    }
  </style>
</head>
<body>
  <h1>My 家計簿</h1>

  <div class="card">
    <h2>今月の支出</h2>
    <div class="total" id="total">0円</div>
  </div>

  <div class="card">
    <h2>支出を登録</h2>
    <input id="date" type="date">
    <input id="name" placeholder="内容（例：スーパー）">
    <input id="amount" type="number" placeholder="金額">
    <select id="category">
      <option>食費</option>
      <option>日用品</option>
      <option>交通費</option>
      <option>光熱費</option>
      <option>通信費</option>
      <option>教育費</option>
      <option>医療費</option>
      <option>その他</option>
    </select>
    <button onclick="addExpense()">登録する</button>
  </div>

  <div class="card">
    <h2>支出履歴</h2>
    <div id="history"></div>
  </div>

<script>
  let expenses = JSON.parse(
    localStorage.getItem("myKakeibo") || "[]"
  );

  document.getElementById("date").value =
    new Date().toISOString().slice(0,10);

  function save() {
    localStorage.setItem(
      "myKakeibo",
      JSON.stringify(expenses)
    );
    render();
  }

  function addExpense() {
    const name = document.getElementById("name").value.trim();
    const amount = Number(document.getElementById("amount").value);
    const date = document.getElementById("date").value;
    const category = document.getElementById("category").value;

    if (!name || !date || !Number.isFinite(amount) || amount <= 0) {
      alert("内容・日付・金額を正しく入力してください");
      return;
    }

    expenses.push({
      id: Date.now(),
      name, amount, date, category
    });

    document.getElementById("name").value = "";
    document.getElementById("amount").value = "";
    save();
  }

  function deleteExpense(id) {
    if (!confirm("この支出を削除しますか？")) return;
    expenses = expenses.filter(e => e.id !== id);
    save();
  }

  function render() {
    const month = new Date().toISOString().slice(0,7);
    const current = expenses.filter(e => e.date.startsWith(month));
    const total = current.reduce((sum,e) => sum + e.amount, 0);

    document.getElementById("total").textContent =
      total.toLocaleString("ja-JP") + "円";

    document.getElementById("history").innerHTML =
      expenses.slice().sort((a,b) => b.date.localeCompare(a.date))
      .map(e => `
        <div class="item">
          <strong>${escapeHtml(e.name)}</strong>
          <br>${e.date} / ${escapeHtml(e.category)}
          <br>${e.amount.toLocaleString("ja-JP")}円
          <button class="delete" onclick="deleteExpense(${e.id})">削除</button>
        </div>
      `).join("") || "まだ登録がありません";
  }

  function escapeHtml(value) {
    return String(value).replace(/[&<>"']/g, c => ({
      "&":"&amp;","<":"&lt;",">":"&gt;",
      '"':"&quot;","'":"&#39;"
    })[c]);
  }

  render();
</script>
</body>
</html>

