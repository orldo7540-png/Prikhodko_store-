<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Парикмахерская "Стиль"</title>
<style>
  body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #0d0d0d;
    color: #fff;
  }

  header {
    background-color: #4b0082; /* фиолетовый */
    padding: 20px;
    text-align: center;
  }

  header h1 {
    margin: 0;
    font-size: 2em;
  }

  nav {
    margin-top: 10px;
  }

  nav a {
    color: #fff;
    margin: 0 15px;
    text-decoration: none;
    font-weight: bold;
  }

  section {
    padding: 40px 20px;
  }

  /* Галерея */
  .gallery {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    justify-content: center;
  }

  .gallery img {
    width: 200px;
    height: 150px;
    object-fit: cover;
    border: 2px solid #4b0082;
    border-radius: 5px;
  }

  /* Форма обратной связи */
  .contact-form {
    max-width: 600px;
    margin: 0 auto;
  }

  .contact-form label {
    display: block;
    margin-top: 15px;
    margin-bottom: 5px;
  }

  .contact-form input,
  .contact-form textarea {
    width: 100%;
    padding: 10px;
    border: 1px solid #4b0082;
    border-radius: 3px;
    background-color: #222;
    color: #fff;
  }

  .contact-form button {
    margin-top: 20px;
    padding: 12px 25px;
    background-color: #4b0082;
    color: #fff;
    border: none;
    border-radius: 3px;
    cursor: pointer;
    font-size: 1em;
  }
  .contact-form button:hover {
    background-color: #6a0dad;
  }

  footer {
    background-color: #4b0082;
    text-align: center;
    padding: 15px;
    margin-top: 40px;
  }
</style>
</head>
<body>

<header>
  <h1>Парикмахерская "Стиль"</h1>
  <nav>
    <a href="#galereya">Галерея</a>
    <a href="#kontakt">Обратная связь</a>
  </nav>
</header>

<section id="galereya">
  <h2 style="text-align:center;">Наши работы</h2>
  <div class="gallery">
    <!-- Здесь вставьте свои фото -->
    <img src="https://via.placeholder.com/200x150/4b0082/ffffff?text=Прическа+1" alt="Прическа 1" />
    <img src="https://via.placeholder.com/200x150/4b0082/ffffff?text=Прическа+2" alt="Прическа 2" />
    <img src="https://via.placeholder.com/200x150/4b0082/ffffff?text=Прическа+3" alt="Прическа 3" />
    <img src="https://via.placeholder.com/200x150/4b0082/ffffff?text=Прическа+4" alt="Прическа 4" />
  </div>
</section>

<section id="kontakt">
  <h2 style="text-align:center;">Обратная связь</h2>
  <div class="contact-form">
    <form action="#" method="post">
      <label for="name">Имя:</label>
      <input type="text" id="name" name="name" required />

      <label for="email">Email:</label>
      <input type="email" id="email" name="email" required />

      <label for="message">Сообщение:</label>
      <textarea id="message" name="message" rows="5" required></textarea>

      <button type="submit">Отправить</button>
    </form>
  </div>
</section>

<footer>
  <p>&copy; 2024 Парикмахерская "Стиль". Все права защищены.</p>
</footer>

</body>
</html>
