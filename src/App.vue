<template>
  <div class="container">
    <h1 class="main-title">Voice Conversion Audio Comparison</h1>

    <div 
      v-for="scenario in scenarios" 
      :key="scenario.id" 
      class="scenario-card"
    >
      <!-- GAMBAR ILUSTRASI -->
      <img 
        :src="scenario.image" 
        alt="Scenario Illustration"
        class="scenario-image"
      />

      <h2 class="scenario-title">{{ scenario.title }}</h2>

      <div class="audio-list">
        <div 
          v-for="audio in scenario.audios" 
          :key="audio.label" 
          class="audio-box"
        >
          <p class="audio-label">{{ audio.label }}</p>
          <audio controls :src="audio.src" class="audio-player"></audio>
        </div>
      </div>

    </div>
  </div>
</template>

<script>
export default {
  name: "App",

  data() {
    return {
      scenarios: [
        {
          id: "m2m",
          title: "Male → Male",
          image: new URL('./assets/images/male-to-male.png', import.meta.url).href,
          audios: [
            { label: "Original", src: new URL('./assets/audio/male-to-male/original.wav', import.meta.url).href },
            { label: "LSGAN Conversion", src: new URL('./assets/audio/male-to-male/lsgan.wav', import.meta.url).href },
            { label: "Hinge Loss Conversion", src: new URL('./assets/audio/male-to-male/hinge.wav', import.meta.url).href },
            { label: "Target", src: new URL('./assets/audio/male-to-male/target.wav', import.meta.url).href },
          ]
        },

        {
          id: "m2f",
          title: "Male → Female",
          image: new URL('./assets/images/male-to-female.png', import.meta.url).href,
          audios: [
            { label: "Original", src: new URL('./assets/audio/male-to-female/original.wav', import.meta.url).href },
            { label: "LSGAN Conversion", src: new URL('./assets/audio/male-to-female/lsgan.wav', import.meta.url).href },
            { label: "Hinge Loss Conversion", src: new URL('./assets/audio/male-to-female/hinge.wav', import.meta.url).href },
            { label: "Target", src: new URL('./assets/audio/male-to-female/target.wav', import.meta.url).href },
          ]
        },

        {
          id: "f2m",
          title: "Female → Male",
          image: new URL('./assets/images/female-to-male.png', import.meta.url).href,
          audios: [
            { label: "Original", src: new URL('./assets/audio/female-to-male/original.wav', import.meta.url).href },
            { label: "LSGAN Conversion", src: new URL('./assets/audio/female-to-male/lsgan.wav', import.meta.url).href },
            { label: "Hinge Loss Conversion", src: new URL('./assets/audio/female-to-male/hinge.wav', import.meta.url).href },
            { label: "Target", src: new URL('./assets/audio/female-to-male/target.wav', import.meta.url).href },
          ]
        },

        {
          id: "f2f",
          title: "Female → Female",
          image: new URL('./assets/images/female-to-female.png', import.meta.url).href,
          audios: [
            { label: "Original", src: new URL('./assets/audio/female-to-female/original.wav', import.meta.url).href },
            { label: "LSGAN Conversion", src: new URL('./assets/audio/female-to-female/lsgan.wav', import.meta.url).href },
            { label: "Hinge Loss Conversion", src: new URL('./assets/audio/female-to-female/hinge.wav', import.meta.url).href },
            { label: "Target", src: new URL('./assets/audio/female-to-female/target.wav', import.meta.url).href },
          ]
        }
      ]
    };
  }
};
</script>

<style>
body {
  background: #f4f4f4;
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
}

.container {
  max-width: 900px;
  margin: auto;
  padding: 20px;
}

.main-title {
  text-align: center;
  margin-bottom: 25px;
  font-size: 28px;
  font-weight: bold;
}

.scenario-card {
  background: white;
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 35px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}

/* Gambar kan menyesuaikan lebar card */
.scenario-image {
  width: 100%;
  height: auto;
  margin-bottom: 10px;
  border-radius: 10px;
}

.scenario-title {
  text-align: center;
  margin: 10px 0 20px;
  font-size: 22px;
  font-weight: 600;
}

.audio-list {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.audio-box {
  display: flex;
  flex-direction: column;
}

.audio-label {
  margin-bottom: 6px;
  font-weight: 600;
}

.audio-player {
  width: 100%;
}
</style>
