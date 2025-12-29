<!DOCTYPE html>
<html lang="mr">
<head>
<meta charset="UTF-8">
<title>सुग्रणिचा खोपरा – रेसिपी नियोजन</title>

<style>
body {
  font-family: Arial, sans-serif;
  background: #fff6ec;
  padding: 20px;
}
h1 {
  text-align: center;
  color: #7b2c1c;
}
.controls {
  text-align: center;
  margin-bottom: 20px;
}
.recipe {
  background: white;
  padding: 12px;
  margin-bottom: 12px;
  border-radius: 10px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}
.recipe h3 {
  margin: 0;
  color: #d35400;
}
.meta {
  font-size: 14px;
  margin-top: 3px;
}
.box {
  background: #fef3e2;
  padding: 8px;
  border-radius: 6px;
  margin-top: 6px;
  font-size: 13px;
}
button {
  margin-top: 8px;
  padding: 6px 12px;
  border: none;
  background: #27ae60;
  color: white;
  border-radius: 6px;
  cursor: pointer;
}
button:disabled {
  background: gray;
  cursor: not-allowed;
}
.shopping {
  background: #eafaf1;
  padding: 12px;
  border-radius: 10px;
  margin-top: 25px;
}
</style>
</head>

<body>

<h1>🍲 सुग्रणिचा खोपरा</h1>

<div id="recipes"></div>

<div class="shopping">
  <h3>🛒 खरेदी यादी (निश्चित केलेल्या रेसिपी)</h3>
  <ul id="shoppingList"></ul>
</div>

<script>
const शूटवेळ = "संध्याकाळी ६:४५";
const दिवस = ["Monday","Wednesday","Friday","Sunday"];
const खरेदीसेट = new Set();

const घटकनकाशा = {
  Rice:["तांदूळ","मीठ","पाणी"],
  Dal:["डाळ","मीठ","हळद"],
  Halwa:["रवा","तूप","साखर","दूध"],
  Poha:["पोहा","कांदा","तेल","मीठ"],
  Dosa:["तांदूळ","उडीद डाळ","मीठ"],
  Sabzi:["भाज्या","तेल","मसाले"]
};

const रेसिपी = [];

// 🔴 ठरलेली रेसिपी
रेसिपी.push({
  नाव:"हलवा",
  तारीख:"३१ डिसेंबर २०२५",
  घटक:घटकनकाशा.Halwa,
  निश्चित:false
});

// 🟢 २०२६ वेळापत्रक (आठवड्यात ४ दिवस)
let तारीख = new Date("2026-01-01");
let नावे = ["पोहा","भात","डाळ","भाजी","डोसा","उपमा","खिचडी"];
let i = 0;

while (तारीख.getFullYear() === 2026) {
  if (दिवस.includes(तारीख.toLocaleDateString("en-US",{weekday:"long"}))) {
    let नाव = नावे[i % नावे.length];
    रेसिपी.push({
      नाव:नाव,
      तारीख:तारीख.toDateString(),
      घटक:
        नाव.includes("भात")?घटकनकाशा.Rice:
        नाव.includes("डाळ")?घटकनकाशा.Dal:
        नाव.includes("पोहा")?घटकनकाशा.Poha:
        नाव.includes("डोसा")?घटकनकाशा.Dosa:
        घटकनकाशा.Sabzi,
      निश्चित:false
    });
    i++;
  }
  तारीख.setDate(तारीख.getDate()+1);
}

function रेसिपीनिश्चितकरा(index) {
  const र = रेसिपी[index];
  र.निश्चित = true;
  र.घटक.forEach(g => खरेदीसेट.add(g));
  दाखवा();
}

function दाखवा() {
  const container = document.getElementById("recipes");
  const shop = document.getElementById("shoppingList");

  container.innerHTML = "";
  shop.innerHTML = "";

  रेसिपी.forEach((r,idx) => {
    const div = document.createElement("div");
    div.className = "recipe";
    div.innerHTML = `
      <h3>${r.नाव}</h3>
      <div class="meta">📅 तारीख: ${r.तारीख}</div>
      <div class="meta">⏰ शूट वेळ: ${शूटवेळ}</div>
      <div class="box">
        नमस्कार मित्रांनो, आज आपण <b>${r.नाव}</b> ही स्वादिष्ट रेसिपी बनवणार आहोत.
        व्हिडिओ शेवटपर्यंत नक्की पहा आणि सुग्रणिचा खोपरा चॅनलला सबस्क्राईब करा.
      </div>
      <button onclick="रेसिपीनिश्चितकरा(${idx})" ${r.निश्चित?"disabled":""}>
        ${r.निश्चित?"✔ रेसिपी निश्चित":"✅ रेसिपी निश्चित करा"}
      </button>
    `;
    container.appendChild(div);
  });

  खरेदीसेट.forEach(i => {
    const li = document.createElement("li");
    li.textContent = i;
    shop.appendChild(li);
  });
}

दाखवा();
</script>

</body>
</html>
