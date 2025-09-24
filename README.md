<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Seth Tony Lekas - Official Website</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; padding: 0; line-height: 1.6; background: #f4f4f4; color: #333; }
    header { background: #111; color: #fff; padding: 20px 0; text-align: center; }
    nav { margin: 10px 0; }
    nav a { margin: 0 10px; color: #fff; text-decoration: none; font-weight: bold; }
    .container { width: 90%; max-width: 1000px; margin: 20px auto; background: #fff; padding: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); }
    h1, h2 { color: #111; }
    img { max-width: 100%; border-radius: 10px; }
    footer { text-align: center; padding: 20px; background: #111; color: #fff; margin-top: 20px; }
    .section { margin-bottom: 40px; }
    #article-list li { list-style: none; margin: 10px 0; }
    #article-list img { vertical-align: middle; }
  </style>
</head>
<body>
  <header>
    <h1>Seth Tony Lekas</h1>
    <p>Official Website</p>
    <nav>
      <a href="#about">About</a>
      <a href="#articles">Articles</a>
      <a href="#quicklinks">Quick Links</a>
    </nav>
  </header>

  <div class="container">
    <div id="about" class="section">
      <h2>About Seth</h2>
      <p>Welcome to the official website of Seth Tony Lekas. Here you’ll find updates on projects, performances, and features in the music and creative arts scene.</p>
    </div>

    <div id="articles" class="section">
      <h2>Articles</h2>
      <ul id="article-list"></ul>
    </div>

    <div id="quicklinks" class="section">
      <h2>Quick Links</h2>
      <ul>
        <li><a href="https://www.youtube.com/@fernwehxproductions4004" target="_blank">FernwehX Productions YouTube</a></li>
      </ul>
    </div>
  </div>

  <footer>
    <p>&copy; 2025 Seth Tony Lekas. All Rights Reserved.</p>
  </footer>

  <script>
  // Dynamic article list
  const articles = [
    {
      title: "Battle of the Bands: Blit.zBand’s Semi-Final Triumph",
      file: "articles/battle-of-the-bands.html",
      img: "photos/battle1.jpg"
    },
    {
      title: "New Release: Studio Gear Upgrades",
      file: "articles/new-release.html",
      img: "photos/newrelease.jpg"
    }
  ];

  const list = document.getElementById("article-list");
  articles.forEach(article => {
    const li = document.createElement("li");
    li.innerHTML = `
      <a href="${article.file}">
        <img src="${article.img}" alt="${article.title}" style="width:100px;height:auto;border-radius:8px;margin-right:10px;">
        ${article.title}
      </a>`;
    list.appendChild(li);
  });
  </script>
</body>
</html>
