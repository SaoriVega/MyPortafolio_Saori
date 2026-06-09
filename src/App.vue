<script setup>import fotoSaori from './sao.JPG'
import postt from './postt.jpg'
import jakee from './jakee.jpg'
import rosa from './rosa.jpg'
import vocary from './vocary.jpg'
import tablero from './tablero.jpg'
import marcador from './marcador.jpg'
</script>


<template>

  <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
    <div class="container">
      <a class="navbar-brand" href="#">Mi Portafolio</a>

      <button class="navbar-toggler" type="button" data-bt-toggle="collapse" data-bt-target="#menu">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="menu">
        <ul class="navbar-nav ms-auto">

          <li class="nav-item">
            <a class="nav-link" href="#home">Home</a>
          </li>
          
          <li class="nav-item">
            <a class="nav-link" href="#about">About Me</a>
          </li>

          <li class="nav-item">
            <a class="nav-link" href="#gallery">Gallery</a>
          </li>

          <li class="nav-item">
            <a class="nav-link" href="#contact">Contact</a>
          </li>

        </ul>
      </div>
    </div>
  </nav>

  <section id="home" class="container mt-5">
    <div class="text-center">

     <h1 class="display-3">Mi portafolio</h1>
     <p class="lead">Bienvenido a mi porfatolio</p>
     <p>Estudiante de TICS en Entornos Virtuales y Negocios Digitales</p>

    </div>
  </section>


 <!--About Me-->
  <section id="about" class="container mt-5">
    <div class="row align-items-center">
      <div class="col-md-4 tetx-center">

        <img :src="fotoSaori" class="img-fluid rounded-circle" alt="Yo">
      </div>

      <div class="col-md-8">
        <h2>About Me</h2>
        <p>Mi nombre es Saori Vega y actualmente estudio la carrera de Tecnologías de la Información y Comunicación en Entornos Virtuales y Negocios Digitales.
</p>
        <p>Me apasiona la parte creativa y visual de la tecnología, especialmente el diseño de interfaces, el marketing digital y el desarrollo de proyectos que combinan funcionalidad con una experiencia atractiva para los usuarios. Disfruto trabajar con colores, elementos visuales y herramientas que permiten transformar ideas en experiencias digitales innovadoras.
</p>
        <p>Además, tengo un gran interés en el modelado 3D y el diseño digital, por lo que me gusta explorar programas como Blender para desarrollar nuevas habilidades creativas y técnicas. </p>
      </div>
    </div>
  </section>


  <!--Gallery-->
  <section id="gallery" class="container mt-5">
    <h2 class="text-center mb-4">Gallery</h2>
    
    <div class="row">

      <div class="col-md-4 mb-4">
        <div class="card h-100">
          <img :src="postt" class="card-img-top gallery-img" alt="Proyecto 1">
          <div class="card-body">
            <h5 class="card-title">Post crochet</h5>
            <p class="card-text">Elaboración de publicación para una página de crochet.</p>
          </div>
        </div>
      </div>

      <div class="col-md-4 mb-4">
        <div class="card h-100">
          <img :src="jakee" class="card-img-top gallery-img" alt="Proyecto 2">
          <div class="card-body">
            <h5 class="card-title">Animacón Stop-Motion</h5>
            <p clas="card-text">Jake el perro se convierte en una animación donde se saca una foto por movimiento.</p>
          </div>
        </div>
      </div>

      <div class="col-md-4 mb-4">
        <div class="card h-100">
          <img :src="rosa" class="card-img-top gallery-img" alt="Proyecto 3">
          <div class="card-body">
            <h5 class="card-title">Animación cuadro por cuadro</h5>
            <p clas="card-text">Animación de kirby donde al pasar las tarjetitas rápidamente se convierte en un movimiento diferente.</p>
          </div>
        </div>
      </div>

      <div class="col-md-4 mb-4">
        <div class="card h-100">
          <img :src="vocary" class="card-img-top gallery-img" alt="Proyecto 4">
          <div class="card-body">
            <h5 class="card-title">Vocary</h5>
            <p clas="card-text">Proyecto de integradora.</p>
          </div>
        </div>
      </div>

      <div class="col-md-4 mb-4">
        <div class="card h-100">
          <img :src="tablero" class="card-img-top gallery-img" alt="Proyecto 5">
          <div class="card-body">
            <h5 class="card-title">Modelado en Blender</h5>
            <p clas="card-text">Modelado 3D en blender sobre un tablero de ajedrez junto a sus piezas.</p>
          </div>
        </div>
      </div>

      <div class="col-md-4 mb-4">
        <div class="card h-100">
          <img :src="marcador" class="card-img-top gallery-img" alt="Proyecto 6">
          <div class="card-body">
            <h5 class="card-title">Marcador en Unity</h5>
            <p clas="card-text">Elaboracón de un marcador para el programa Unity.</p>
          </div>
        </div>
      </div>
    </div>
  </section>


  <!--Contact-->
  <section id="contact" class="container mt-5 mb-5">
    <h2 class="text-center mb-4">Contact</h2>
    <div class="row justify-content-center">
      <div class="col-md-6">

        <form>

          <div class="mb-3">
            <label class="form-label">Name</label>
            <input type="text" class="form-control" placeholder="Enter your name">
          </div>

          <div class="mb-3">
            <label class="form-label">Email</label>
            <input type="email" class="form-control" placeholder="Enter your email">
          </div>

          <div class="mb-3">
            <label class="form-label">Message</label>
            <textarea class="form-control" rows="4" placeholder="Write your message"></textarea>
          </div>

          <button type="submit" class="btn btn-dark">Send Mesaage</button>

        </form>

      </div>
    </div>
  </section>


  <!--Footer-->
  <footer class="bg-dark text-white text-center py-4">
    <p>2026 Saori Vega</p>
    <p>Estudiante de TICS en Entornos Virtuales y Negocios Digitales</p>
  </footer>

</template>

<style scoped>
  html {
    scroll-behavior: smooth;
  }

  .gallery-img {
    height: 300px;
    width: 100%;
    object-fit: cover;
  }

</style>

