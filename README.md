# ikariam-m-d
הכנסת נתונים לגבי שדרוג חיילים בבית מלאכה
<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>מערכת דירוגי ברית - איקרים</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <div class="container">
    <h1>מערכת דירוגי ברית - איקרים</h1>

    <section class="card">
      <h2>טופס הגשה</h2>
      <form id="upgradeForm">
        <label>שם שחקן:</label>
        <input type="text" id="player" required>

        <label>קטגוריה:</label>
        <select id="category">
          <option>רגלי</option>
          <option>ימי</option>
        </select>

        <label>יחידה:</label>
        <select id="unit">
          <option>נושא חרב</option>
          <option>רובאי</option>
          <option>פלנקס</option>
          <option>ענק קיטור</option>
          <option>גירוקופטר</option>
          <option>מפציץ</option>
          <option>אייל-ברזל</option>
          <option>מרגמה</option>
          <option>ספינת איל-ברזל</option>
          <option>להביור</option>
          <option>ספינת מרגמה</option>
          <option>קיטור ניגוח</option>
          <option>ספינת טילים</option>
          <option>צוללת</option>
          <option>סירת מרוץ ממונעת</option>
          <option>נושא מפצצים</option>
        </select>

        <label>הגנה / התקפה:</label>
        <select id="type">
          <option>הגנה</option>
          <option>התקפה</option>
        </select>

        <label>רמת שדרוג:</label>
        <input type="number" id="level" required>

        <label>קישור הוכחה / תמונה:</label>
        <input type="text" id="proof">

        <label>תמונה של היחידה (ממחשב):</label>
        <input type="file" id="unitImg" accept="image/*">

        <button type="submit">שליחה</button>
      </form>
    </section>

    <section class="card">
      <h2>דוח הגשות</h2>
      <table id="dataTable">
        <thead>
          <tr>
            <th>שחקן</th>
            <th>קטגוריה</th>
            <th>יחידה</th>
            <th>תמונה</th>
            <th>סוג</th>
            <th>רמה</th>
            <th>הוכחה</th>
          </tr>
        </thead>
        <tbody></tbody>
      </table>
      <button id="clear">נקה הכל</button>
    </section>
  </div>

<script src="app.js"></script>
</body>
</html>
body {
  background: #0d1117;
  color: white;
  font-family: Arial;
  margin: 0;
  padding: 20px;
}

.container {
  max-width: 900px;
  margin: auto;
}

.card {
  background: #161b22;
  padding: 20px;
  margin-top: 20px;
  border-radius: 12px;
  box-shadow: 0 0 10px #000;
}

h1, h2 { text-align: center; }

input, select {
  width: 100%;
  padding: 10px;
  margin-top: 6px;
  margin-bottom: 12px;
  border-radius: 8px;
  border: none;
}

button {
  width: 100%;
  padding: 12px;
  background: #238636;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
}
button:hover { background: #2ea043; }

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 15px;
}
th, td {
  padding: 10px;
  border-bottom: 1px solid #30363d;
  text-align: center;
}
td img {
  width: 50px;
  height: 50px;
}
const form = document.getElementById("upgradeForm");
const tableBody = document.querySelector("#dataTable tbody");
const clearBtn = document.getElementById("clear");
const unitImgInput = document.getElementById("unitImg");

function loadData() {
  const data = JSON.parse(localStorage.getItem("upgrades") || "[]");
  tableBody.innerHTML = "";
  data.forEach(row => addRow(row));
}

function addRow(row) {
  const tr = document.createElement("tr");
  tr.innerHTML = `
    <td>${row.player}</td>
    <td>${row.category}</td>
    <td>${row.unit}</td>
    <td>${row.img ? '<img src="' + row.img + '" />' : ''}</td>
    <td>${row.type}</td>
    <td>${row.level}</td>
    <td><a href="${row.proof}" target="_blank">לצפייה</a></td>
  `;
  tableBody.appendChild(tr);
}

form.addEventListener("submit", (e) => {
  e.preventDefault();

  const file = unitImgInput.files[0];

  if (file) {
    const reader = new FileReader();
    reader.onload = function(event) {
      saveEntry(event.target.result);
    };
    reader.readAsDataURL(file);
  } else {
    saveEntry(null);
  }
});

function saveEntry(imgData) {
  const entry = {
    player: player.value,
    category: category.value,
    unit: unit.value,
    type: type.value,
    level: level.value,
    proof: proof.value,
    img: imgData
  };

  const data = JSON.parse(localStorage.getItem("upgrades") || "[]");
  data.push(entry);
  localStorage.setItem("upgrades", JSON.stringify(data));

  addRow(entry);
  form.reset();
}

clearBtn.addEventListener("click", () => {
  localStorage.removeItem("upgrades");
  tableBody.innerHTML = "";
});

loadData();
