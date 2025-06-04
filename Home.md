<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mary Angeli Cerámica</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Libre+Baskerville&family=Quicksand:wght@400;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --verde: #A3C9A8;
      --crema: #F6F1E7;
      --celeste: #A9D6E5;
      --marron-claro: #D9BFA9;
    }

    body {
      background-color: var(--crema);
      font-family: 'Quicksand', sans-serif;
      color: #333;
    }

    header {
      background-image: url('Logo.jpg');
      background-size: cover;
      background-position: center;
      color: white;
      padding: 6rem 0;
      text-align: center;
    }

    header h1 {
      font-family: 'Libre Baskerville', serif;
      font-size: 3rem;
      background-color: rgba(0,0,0,0.4);
      display: inline-block;
      padding: 0.5rem 1rem;
    }

    nav {
      background-color: white;
      box-shadow: 0 4px 6px rgba(0,0,0,0.05);
    }

    .nav-link {
      color: #444;
      font-weight: 600;
    }

    .nav-link:hover {
      color: var(--verde);
    }

    section {
      padding: 5rem 0;
    }

    h2 {
      font-family: 'Libre Baskerville', serif;
      color: var(--verde);
      margin-bottom: 2rem;
    }

    .btn-custom {
      background-color: var(--verde);
      color: white;
      border: none;
    }

    .btn-custom:hover {
      background-color: #8ABF96;
    }

    footer {
      background-color: var(--celeste);
      color: #444;
    }

    .producto-img {
      max-width: 100%;
      border-radius: 1rem;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
      margin-bottom: 1rem;
    }
  </style>
</head>
<body>
  <nav class="navbar navbar-expand-lg">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#">Mary Angeli</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link" href="#nosotros">Nosotros</a></li>
          <li class="nav-item"><a class="nav-link" href="#clases">Clases</a></li>
          <li class="nav-item"><a class="nav-link" href="#productos">Productos</a></li>
          <li class="nav-item"><a class="nav-link" href="#contacto">Contacto</a></li>
        </ul>
      </div>
    </div>
  </nav>

  <header>
    <div class="container">
      <h1>Mary Angeli Cerámica</h1>
      <p class="lead">Donde lo artesanal y lo creativo van de la mano</p>
    </div>
  </header>

  <section id="nosotros" class="text-center">
    <div class="container">
      <h2>¿Quiénes Somos?</h2>
      <p class="mx-auto" style="max-width: 800px;">Mary Angeli Cerámica es un taller de cerámica ubicado en Zona Norte, donde lo artesanal y lo creativo van de la mano. Detrás del proyecto está Mary, ceramista y docente, que encontró en la arcilla una forma de crear, conectar y compartir. El taller nació con la idea de ofrecer un espacio tranquilo y accesible para que cualquier persona —con o sin experiencia— pueda aprender, probar técnicas y llevarse algo hecho con sus propias manos.</p>
    </div>
  </section>

  <section id="clases" class="bg-light text-center">
    <div class="container">
      <h2>🎨 Clases de Cerámica</h2>
      <p>Para todos los niveles: principiantes o avanzados.</p>
      <div class="row justify-content-center">
        <div class="col-md-6 text-start">
          <h5>Modalidades:</h5>
          <ul>
            <li>Clases grupales semanales:<br>Lunes 13–15 hs · Miércoles 13–15 y 17–19 hs · Jueves 14–16 hs</li>
            <li>Talleres intensivos: Sábados 14–18 hs</li>
          </ul>
          <h5>Contenido:</h5>
          <ul>
            <li>Modelado a mano y torno</li>
            <li>Esmaltado y decoración</li>
            <li>Cocción en horno</li>
            <li>Proyectos personales</li>
          </ul>
          <p>✨ No necesitás experiencia previa ni materiales. Todo está incluido.</p>
        </div>
        <div class="col-md-4">
          <img src="Taza verde.jpg" alt="Clase de cerámica taza verde" class="producto-img">
        </div>
      </div>
    </div>
  </section>

  <section id="productos" class="text-center">
    <div class="container">
      <h2>🛍 Piezas y Productos Personalizados</h2>
      <p class="mx-auto" style="max-width: 800px;">Encontrá piezas únicas hechas a mano: tazas, platos, juegos de té, macetas, jarrones y objetos decorativos. También realizamos regalos personalizados para eventos especiales. ¿Tenés una idea? ¡La hacemos realidad!</p>
      <div class="row justify-content-center mt-4">
        <div class="col-md-4">
          <img src="Taza.jpg" alt="Taza artesanal" class="producto-img">
        </div>
        <div class="col-md-4">
          <img src="Platos.jpg" alt="Platos decorativos" class="producto-img">
        </div>
      </div>
    </div>
  </section>

  <section id="contacto" class="bg-light text-center">
    <div class="container">
      <h2>📲 Contacto</h2>
      <p><strong>Teléfono / WhatsApp:</strong> 1122942602</p>
      <p><strong>Instagram:</strong> @maryangeliceramica</p>
      <p><strong>Facebook:</strong> Mary Angeli Cerámica</p>
      <p><strong>Ubicación:</strong> San Isidro, Zona Norte (Buenos Aires)<br><em>La dirección exacta se comparte al confirmar tu clase o encargo.</em></p>
      <p>Escribinos para reservar tu clase, pedir una pieza personalizada o simplemente saludarnos 🌸</p>
    </div>
  </section>

  <footer class="text-center py-4">
    <p class="mb-0">&copy; 2025 Mary Angeli Cerámica · Todos los derechos reservados</p>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
