<!DOCTYPE html>  
<html lang="es">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>Taro Lab | Agua 100% Natural</title>  
  <style>  
    * {  
      margin: 0;  
      padding: 0;  
      box-sizing: border-box;  
      font-family: Arial, sans-serif;  
    }  
  
    body {  
      background: linear-gradient(135deg, #2b003d, #6a00b8, #9d4edd);  
      color: white;  
    }  
  
    header {  
      min-height: 100vh;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      padding: 40px 20px;  
      text-align: center;  
    }  
  
    .hero {  
      max-width: 1100px;  
    }  
  
    .hero h1 {  
      font-size: 4rem;  
      text-transform: uppercase;  
      font-weight: bold;  
    }  
  
    .hero h2 {  
      font-size: 2rem;  
      margin: 10px 0;  
      color: #d9b3ff;  
    }  
  
    .hero p {  
      max-width: 700px;  
      margin: 20px auto;  
      line-height: 1.8;  
      font-size: 1.1rem;  
    }  
  
    .btn {  
      display: inline-block;  
      margin-top: 20px;  
      padding: 15px 35px;  
      background: white;  
      color: #6a00b8;  
      border-radius: 50px;  
      text-decoration: none;  
      font-weight: bold;  
    }  
  
    .section {  
      padding: 70px 20px;  
      text-align: center;  
    }  
  
    .section h2 {  
      font-size: 2.5rem;  
      margin-bottom: 30px;  
    }  
  
    .cards {  
      display: flex;  
      flex-wrap: wrap;  
      justify-content: center;  
      gap: 20px;  
    }  
  
    .card {  
      background: rgba(255,255,255,0.12);  
      padding: 25px;  
      border-radius: 20px;  
      width: 250px;  
    }  
  
    footer {  
      text-align: center;  
      padding: 40px 20px;  
      background: rgba(0,0,0,0.2);  
    }  
  
    /* BOTÓN WHATSAPP */  
    .whatsapp {  
      position: fixed;  
      width: 65px;  
      height: 65px;  
      bottom: 25px;  
      right: 25px;  
      background-color: #25D366;  
      border-radius: 50%;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);  
      z-index: 1000;  
      text-decoration: none;  
    }  
  
    .whatsapp img {  
      width: 38px;  
      height: 38px;  
    }  
  
    @media(max-width:768px){  
      .hero h1 {  
        font-size: 2.8rem;  
      }  
  
      .hero h2 {  
        font-size: 1.4rem;  
      }  
    }  
  </style>  
</head>  
<body>  
  
  <header>  
    <div class="hero">  
      <h1>Taro Lab</h1>  
      <h2>Agua de Taro 100% Natural</h2>  
      <p>  
        Refrescante, deliciosa y única. Sin conservadores, siempre fresca y lista para acompañarte.  
        Próximamente más sabores para que disfrutes aún más.  
      </p>  
      <a href="https://wa.me/524494934479?text=Hola,%20quiero%20hacer%20un%20pedido%20de%20Taro%20Lab" class="btn" target="_blank">  
        Pedir por WhatsApp  
      </a>  
    </div>  
  </header>  
  
  <section class="section">  
    <h2>¿Por qué Taro Lab?</h2>  
    <div class="cards">  
      <div class="card">  
        <h3>100% Natural</h3>  
        <p>Sabor premium con ingredientes de calidad.</p>  
      </div>  
      <div class="card">  
        <h3>Sin Conservadores</h3>  
        <p>Frescura auténtica en cada botella.</p>  
      </div>  
      <div class="card">  
        <h3>Próximos Sabores</h3>  
        <p>Tu marca crecerá con nuevas opciones.</p>  
      </div>  
    </div>  
  </section>  
  
  <footer>  
    <p>Pedidos: (449) 493 4479 | (442) 149 4598</p>  
    <p>© 2026 Taro Lab</p>  
  </footer>  
  
  <!-- BOTÓN FLOTANTE WHATSAPP -->  
  <a class="whatsapp" href="https://wa.me/524494934479?text=Hola,%20quiero%20información%20sobre%20Taro%20Lab" target="_blank">  
    <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/WhatsApp.svg" alt="WhatsApp">  
  </a>  
  
</body>  
</html>  
