<template>
  <body>
  <h1>{{ title }}</h1>
  <p>{{ info }}</p>
  <h2>{{ title1 }}</h2>
  <p>{{ info1 }}</p>
  <h3>{{ title2 }}</h3>
  <p>{{ info2 }}</p>
  <h4>{{ title3 }}</h4>
  <div class="gallery">
    <img src="./assets/gallery1.jpg" alt="Photo"/>
    <img src="./assets/gallery2.jpg" alt="Photo"/>
    <img src="./assets/gallery3.jpg" alt="Photo"/>
    <img src="./assets/gallery4.jpg" alt="Photo"/>
  </div>
  </body>
</template>

<script>
    export default {
      data() {
        return {
          title: 'About Gallery App',
          info: 'Disclaimer!!!! This app is not commercial. This app is me pet projects. I developed this app only for my own purposes. This page contains information about Gallery App. This is a simple mobile application built on Expo + React Native that demonstrates a basic implementation of content scrolling. It is equivalent my website Gallery. So my app has different photos. For example, Gallery App has photos cats.',
          title1: 'Functionality',
          info1: 'Features include: content scrolling, smooth scrolling. The app is also an adapted version of the Gallery website for mobile screens.',
          title2: 'Technology',
          info2: 'React Native and Expo.',
          title3: 'Photos my Gallery App'
        }
      }
    }
</script>

<style scoped>
    h1 {
      margin-bottom: 36px;
      text-align: center;
      font-size: 40px;
    }
    p {
      text-align: center;
      margin-top: 36px;
      margin-left: 26px;
      font-size: 28px;
    }
    h2 {
      margin-bottom: 36px;
      text-align: center;
      font-size: 40px;
    }
    h3 {
      margin-bottom: 36px;
      text-align: center;
      font-size: 40px;
    }
    h4 {
      margin-bottom: 36px;
      text-align: center;
      font-size: 40px;
    }
    .gallery {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
      margin: 20px;
      width: 180px;
    }
    .gallery img {
      width: 400px;
      height: auto;
      border-radius: 40px;
    }

    div.desc {
      padding: 15px;
      text-align: center;
    }
</style>
