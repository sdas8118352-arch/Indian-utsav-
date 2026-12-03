# Indian-utsav-
Indian Utsav - Indian Festival Information Website

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Indian Utsav</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #fffaf2;
  color: #292235;
}

header {
  background: linear-gradient(120deg,#ff512f,#dd2476,#7b2ff7);
  color: white;
  text-align: center;
  padding: 30px 15px;
}

header h1 {
  font-size: 34px;
  letter-spacing: 2px;
}

header p {
  margin-top: 10px;
  font-size: 15px;
}

nav {
  background: white;
  padding: 14px;
  text-align: center;
  position: sticky;
  top: 0;
  z-index: 5;
  box-shadow: 0 2px 8px #ddd;
}

nav a {
  text-decoration: none;
  color: #542078;
  font-weight: bold;
  margin: 0 10px;
  font-size: 14px;
}

.language {
  background: #ff672f;
  color: white;
  border: none;
  padding: 9px 15px;
  border-radius: 20px;
  margin-top: 10px;
  cursor: pointer;
}

.hero {
  text-align: center;
  padding: 45px 15px;
  background: linear-gradient(120deg,#ffe0a3,#ffc8dc,#d9c5ff);
}

.hero h2 {
  font-size: 27px;
  color: #76234f;
}

.hero p {
  margin: 12px auto;
  max-width: 500px;
  line-height: 1.6;
}

.search {
  margin-top: 20px;
  padding: 13px;
  width: 90%;
  max-width: 420px;
  border: 2px solid #e8a0a0;
  border-radius: 25px;
  font-size: 15px;
}

section {
  padding: 30px 15px;
}

.section-title {
  text-align: center;
  color: #9b2867;
  margin-bottom: 25px;
  font-size: 25px;
}

.festivals {
  display: grid;
  grid-template-columns:
    repeat(auto-fit,minmax(230px,1fr));
  gap: 20px;
  max-width: 1100px;
  margin: auto;
}

.card {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 5px 18px #ddd;
  transition: 0.2s;
}

.card:hover {
  transform: translateY(-5px);
}

.card img {
  width: 100%;
  height: 175px;
  object-fit: cover;
}

.card-content {
  padding: 17px;
}

.card h3 {
  color: #a42c72;
  margin-bottom: 10px;
}

.card p {
  font-size: 14px;
  line-height: 1.6;
}

.card button {
  background: linear-gradient(90deg,#ff512f,#dd2476);
  color: white;
  border: none;
  padding: 10px 16px;
  border-radius: 20px;
  margin-top: 13px;
  cursor: pointer;
}

.about {
  background: #f4e8ff;
  text-align: center;
  line-height: 1.8;
}

footer {
  background: #30203e;
  color: white;
  text-align: center;
  padding: 22px 12px;
  font-size: 14px;
}

@media(max-width:480px) {
  header h1 { font-size: 28px; }
  nav a { margin: 0 5px; font-size: 12px; }
}
</style>
</head>

<body>

<header>
  <h1>🇮🇳 INDIAN UTSAV</h1>
  <p id="tagline">Celebrate Every Festival, Discover Every Tradition.</p>
  <button class="language" onclick="changeLanguage()">
    বাংলা / English
  </button>
</header>

<nav>
  <a href="#home" id="navHome">Home</a>
  <a href="#festivals" id="navFestivals">Festivals</a>
  <a href="#about" id="navAbout">About</a>
</nav>

<div class="hero" id="home">
  <h2 id="heroTitle">Welcome to Indian Utsav!</h2>
  <p id="heroText">
    Discover India's beautiful festivals, culture,
    traditions and celebrations.
  </p>

  <input
    class="search"
    id="search"
    type="text"
    placeholder="Search a festival..."
    oninput="searchFestival()"
  >
</div>

<section id="festivals">
  <h2 class="section-title" id="festivalTitle">
    🎉 Popular Indian Festivals
  </h2>

  <div class="festivals" id="festivalList"></div>
</section>

<section class="about" id="about">
  <h2 id="aboutTitle">About Indian Utsav</h2>
  <p id="aboutText">
    Indian Utsav is a platform to discover Indian
    festivals, history, culture and traditions.
  </p>
</section>

<footer>
  <p>🇮🇳 Indian Utsav © 2026</p>
  <p id="footerText">Made with ❤️ to celebrate Indian culture.</p>
</footer>

<script>
let bengali = false;

const festivals = [
{
name: "Durga Puja",
bn: "দুর্গাপূজা",
emoji: "🌺",
image: "https://images.unsplash.com/photo-1604608672516-6d5f7c6f7b1c?w=700",
en: "A major festival celebrating Goddess Durga and the victory of good over evil.",
bnDesc: "দেবী দুর্গার আরাধনা এবং অশুভ শক্তির বিরুদ্ধে শুভ শক্তির জয়ের উৎসব।",
enDetail: "Durga Puja is especially celebrated with great enthusiasm in West Bengal. People visit pandals, enjoy cultural programmes and worship Goddess Durga.",
bnDetail: "পশ্চিমবঙ্গে দুর্গাপূজা বিশেষ আনন্দের সঙ্গে পালিত হয়। মানুষ প্যান্ডেল ঘুরে দেখে, সাংস্কৃতিক অনুষ্ঠান উপভোগ করে এবং দেবী দুর্গার পূজা করে।"
},
{
name: "Diwali",
bn: "দীপাবলি",
emoji: "🪔",
image: "https://images.unsplash.com/photo-1605379399642-870262d3d051?w=700",
en: "The festival of lights, symbolising the victory of light over darkness.",
bnDesc: "আলোর উৎসব, যা অন্ধকারের উপর আলোর জয়ের প্রতীক।",
enDetail: "Diwali is celebrated with lamps, decorations, sweets and family gatherings. Customs vary across India.",
bnDetail: "দীপাবলিতে প্রদীপ জ্বালানো, ঘর সাজানো, মিষ্টি বিতরণ এবং পরিবারের সঙ্গে আনন্দ করা হয়।"
},
{
name: "Holi",
bn: "হোলি",
emoji: "🎨",
image: "https://images.unsplash.com/photo-1490750967868-88aa4486c946?w=700",
en: "The colourful festival of joy, friendship and spring.",
bnDesc: "রং, আনন্দ, বন্ধুত্ব এবং বসন্তের উৎসব।",
enDetail: "People celebrate Holi with colours, music, sweets and gatherings.",
bnDetail: "মানুষ রং খেলে, গান গায়, মিষ্টি খায় এবং একসঙ্গে আনন্দ করে হোলি উদযাপন করে।"
},
{
name: "Eid",
bn: "ঈদ",
emoji: "🌙",
image: "https://images.unsplash.com/photo-1519817650390-64a93db51149?w=700",
en: "A joyful Muslim celebration of prayer, charity and togetherness.",
bnDesc: "প্রার্থনা, দান এবং একতার আনন্দময় মুসলিম উৎসব।",
enDetail: "Eid celebrations include prayers, sharing meals, meeting loved ones and giving to people in need.",
bnDetail: "ঈদে নামাজ, একসঙ্গে খাবার খাওয়া, প্রিয়জনদের সঙ্গে দেখা করা এবং অভাবীদের সাহায্য করা হয়।"
},
{
name: "Christmas",
bn: "বড়দিন",
emoji: "🎄",
image: "https://images.unsplash.com/photo-1512389142860-9c449e58a543?w=700",
en: "A Christian festival celebrating the birth of Jesus Christ.",
bnDesc: "যিশু খ্রিস্টের জন্ম উপলক্ষে পালিত খ্রিস্টান উৎসব।",
enDetail: "People celebrate Christmas with decorated trees, church services, gifts and family gatherings.",
bnDetail: "বড়দিনে ক্রিসমাস ট্রি সাজানো, গির্জায় প্রার্থনা, উপহার দেওয়া এবং পরিবারের সঙ্গে আনন্দ করা হয়।"
},
{
name: "Saraswati Puja",
bn: "সরস্বতী পূজা",
emoji: "📚",
image: "https://images.unsplash.com/photo-1577083552431-6e5fd01aa342?w=700",
en: "A festival dedicated to Goddess Saraswati, the goddess of knowledge and learning.",
bnDesc: "বিদ্যা ও জ্ঞানের দেবী সরস্বতীর আরাধনার উৎসব।",
enDetail: "Students and families worship Goddess Saraswati and celebrate learning, music and art.",
bnDetail: "ছাত্রছাত্রী ও পরিবারগুলি দেবী সরস্বতীর পূজা করে এবং শিক্ষা, সংগীত ও শিল্পকে সম্মান জানায়।"
}
];

function renderFestivals(list = festivals) {
  const container = document.getElementById("festivalList");
  container.innerHTML = "";

  list.forEach(f => {
    const card = document.createElement("div");
    card.className = "card";

    const img = document.createElement("img");
    img.src = f.image;
    img.alt = f.name;
    img.loading = "lazy";

    const content = document.createElement("div");
    content.className = "card-content";

    const heading = document.createElement("h3");
    heading.textContent = f.emoji + " " + (bengali ? f.bn : f.name);

    const description = document.createElement("p");
    description.textContent = bengali ? f.bnDesc : f.en;

    const button = document.createElement("button");
    button.textContent = bengali ? "আরও জানুন" : "Learn More";

    button.onclick = () => {
      alert(
        (bengali ? f.bn : f.name) + "\n\n" +
        (bengali ? f.bnDetail : f.enDetail)
      );
    };

    content.append(heading, description, button);
    card.append(img, content);
    container.append(card);
  });
}

function changeLanguage() {
  bengali = !bengali;

  document.getElementById("tagline").textContent =
    bengali ? "প্রতিটি উৎসবের আনন্দ, প্রতিটি ঐতিহ্যের গল্প।" :
    "Celebrate Every Festival, Discover Every Tradition.";

  document.getElementById("navHome").textContent =
    bengali ? "হোম" : "Home";

  document.getElementById("navFestivals").textContent =
    bengali ? "উৎসব" : "Festivals";

  document.getElementById("navAbout").textContent =
    bengali ? "আমাদের সম্পর্কে" : "About";

  document.getElementById("heroTitle").textContent =
    bengali ? "Indian Utsav-এ স্বাগতম!" :
    "Welcome to Indian Utsav!";

  document.getElementById("heroText").textContent =
    bengali ?
    "ভারতের সুন্দর উৎসব, সংস্কৃতি ও ঐতিহ্য আবিষ্কার করো।" :
    "Discover India's beautiful festivals, culture, traditions and celebrations.";

  document.getElementById("search").placeholder =
    bengali ? "উৎসব খুঁজুন..." : "Search a festival...";

  document.getElementById("festivalTitle").textContent =
    bengali ? "🎉 ভারতের জনপ্রিয় উৎসব" :
    "🎉 Popular Indian Festivals";

  document.getElementById("aboutTitle").textContent =
    bengali ? "Indian Utsav সম্পর্কে" : "About Indian Utsav";

  document.getElementById("aboutText").textContent =
    bengali ?
    "ভারতের উৎসব, ইতিহাস, সংস্কৃতি ও ঐতিহ্য জানার একটি প্ল্যাটফর্ম।" :
    "Indian Utsav is a platform to discover Indian festivals, history, culture and traditions.";

  document.getElementById("footerText").textContent =
    bengali ? "ভারতীয় সংস্কৃতির আনন্দ উদযাপনে তৈরি ❤️" :
    "Made with ❤️ to celebrate Indian culture.";

  searchFestival();
}

function searchFestival() {
  const query = document.getElementById("search")
    .value.toLowerCase();

  const results = festivals.filter(f =>
    f.name.toLowerCase().includes(query) ||
    f.bn.includes(query)
  );

  renderFestivals(results);
}

renderFestivals();
</script>

</body>
</html>
