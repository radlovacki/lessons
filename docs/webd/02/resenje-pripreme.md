# Решење припреме за контролни задатак

```html title="index.html"
<!DOCTYPE html>
<html lang="sr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Почетна</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <nav>
      <ul>
        <li><a href="index.html">Почетна</a></li>
        <li><a href="tesla.html">Тесла</a></li>
        <li><a href="autor.html">Аутор</a></li>
      </ul>
    </nav>
  </header>
  <main>
    <h1>Контролни задатак</h1>
    <h2>Веб дизајн</h2>
    <table>
      <caption>Оцене</caption>
      <thead>
        <tr>
          <th>Бр</th>
          <th>Тема</th>
          <th>Оцена</th>
        </tr>
      </thead>
      <tbody>
        <tr><td>1.</td><td>Увод у веб дизајн</td><td>5</td></tr>
        <tr><td>2.</td><td>HTML и CSS</td><td>4</td></tr>
        <tr><td>3.</td><td>Увод у JavaScript</td><td>5</td></tr>
        <tr><td>4.</td><td>Настава у блоку</td><td>4</td></tr>
      </tbody>
      <tfoot>
        <tr><th colspan="2">Просечна оцена</th><td>4,50</td></tr>
      </tfoot>
    </table>
  </main>
  <footer>
    <p>Контролни © 2026 Радловачки Велимир</p>
  </footer>
</body>
</html>
```

```html title="tesla.html"
<!DOCTYPE html>
<html lang="sr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Тесла</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <nav>
      <ul>
        <li><a href="index.html">Почетна</a></li>
        <li><a href="tesla.html">Тесла</a></li>
        <li><a href="autor.html">Аутор</a></li>
      </ul>
    </nav>
  </header>
  <main>
    <h1>Никола Тесла</h1>
    <section>
      <h2>Кратка биографија</h2>
      <p>Никола Тесла био је српски проналазач, инжењер електротехнике и машинства и футуриста. Најпознатији по свом доприносу у пројектовању модерног система напајања наизменичном струјом.</p>
    </section>
    <section>
      <h2>Фотографије</h2>
      <figure>
        <img src="Images/tesla.jpg" alt="Никола Тесла">
        <figcaption>Фотографија Николе Тесле</figcaption>
      </figure>
    </section>
  </main>
  <footer>
    <p>Контролни © 2026 Радловачки Велимир</p>
  </footer>
</body>
</html>
```

```html title="autor.html"
<!DOCTYPE html>
<html lang="sr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Аутор</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <nav>
      <ul>
        <li><a href="index.html">Почетна</a></li>
        <li><a href="tesla.html">Тесла</a></li>
        <li><a href="autor.html">Аутор</a></li>
      </ul>
    </nav>
  </header>
  <main>
    <h1>О аутору</h1>
    <p>Радловачки Велимир, II1, Техничар информационих технологија,
      Школски центар "Никола Тесла", Вршац.</p>
    <section>
      <h2>Локација</h2>
      <iframe src="https://www.google.com/maps?q=Школски центар Никола Тесла Вршац&output=embed" width="100%" height="400" style="border:0" allowfullscreen loading="lazy"></iframe>
    </section>
  </main>
  <footer>
    <p>Контролни © 2026 Радловачки Велимир</p>
  </footer>
</body>
</html>
```

```css title="style.css"
* {
  box-sizing: border-box;
}
 
html, body {
  height: 100%;
  margin: 0;
}
 
body {
  display: flex;
  flex-direction: column;
  background-color: beige;
  color: saddlebrown;
}
 
header, footer {
  flex-shrink: 0;
  background-color: beige;
}
 
header {
  border-bottom: 1px solid saddlebrown;
}
 
footer {
  border-top: 1px solid saddlebrown;
  text-align: center;
}
 
footer p {
  margin: 10px;
}
 
nav ul {
  display: flex;
  justify-content: center;
  list-style: none;
  margin: 0;
  padding: 0;
}
 
nav a {
  display: block;
  padding: 15px 25px;
  color: saddlebrown;
  text-decoration: none;
}
 
nav a:hover {
  background-color: saddlebrown;
  color: beige;
}
 
main {
  flex: 1;
  overflow-y: auto;
  width: 800px;
  max-width: 100%;
  margin: 0 auto;
  padding: 0 20px;
}
 
table {
  border-collapse: collapse;
  width: 100%;
}
 
th, td {
  border: 1px solid saddlebrown;
  padding: 8px;
}
 
figure {
  width: 480px;
  max-width: 100%;
  margin: 0 auto;
  text-align: center;
}
 
figure img {
  display: block;
  width: 480px;
  max-width: 100%;
  border-radius: 10%;
  margin: 0 auto;
}
```
