<template>
  <div class="container">
    <div style="background-color: #000; padding: 15px; border-radius: 15px;">
      <h1>Informações Meteorológicas</h1>
      <div class="input-container">
        <input type="text" v-model="cityInput" class="custom-input" placeholder="Digite sua cidade aqui" @keyup.enter="handleFetch" />
        <button class="custom-button" @click="handleFetch" :disabled="loading">
          <span>{{ loading ? 'Buscando...' : 'Buscar Clima' }}</span>
        </button>
      </div>

      <p v-if="errorMessage" class="error-message">{{ errorMessage }}</p>
      <div class="responseApiContainer" v-if="!data">
        <h2>Digite um endereço correto para obter as informações meteorológicas.</h2>
      </div>
      <div class="responseApiContainer" v-if="data">
        <h2>Resultado</h2>
        <hr />
        <p>{{ data.name }}, {{ data.sys.country }}</p>
        <p>Temperatura: {{ data.main.temp }}°C</p>
        <p>Condição do tempo: {{ data.weather[0].description }}</p>
        <img :src="`https://openweathermap.org/img/wn/${data.weather[0].icon}@2x.png`" alt="Clima" />
      </div>
    </div>
  </div>
</template>

<script>
// Open-Meteo: API gratuita e sem chave (geocodificação + clima atual)
const WEATHER_CODES = {
  0: ['céu limpo', '01'], 1: ['predominantemente limpo', '02'], 2: ['parcialmente nublado', '03'], 3: ['nublado', '04'],
  45: ['neblina', '50'], 48: ['neblina com geada', '50'],
  51: ['garoa fraca', '09'], 53: ['garoa', '09'], 55: ['garoa forte', '09'], 56: ['garoa congelante', '09'], 57: ['garoa congelante forte', '09'],
  61: ['chuva fraca', '10'], 63: ['chuva', '10'], 65: ['chuva forte', '10'], 66: ['chuva congelante', '13'], 67: ['chuva congelante forte', '13'],
  71: ['neve fraca', '13'], 73: ['neve', '13'], 75: ['neve forte', '13'], 77: ['grãos de neve', '13'],
  80: ['pancadas de chuva fracas', '09'], 81: ['pancadas de chuva', '09'], 82: ['pancadas de chuva fortes', '09'],
  85: ['pancadas de neve', '13'], 86: ['pancadas de neve fortes', '13'],
  95: ['trovoada', '11'], 96: ['trovoada com granizo', '11'], 99: ['trovoada com granizo forte', '11']
};

export default {
  data() {
    return {
      cityInput: '',
      errorMessage: null,
      loading: false,
      data: null
    };
  },
  methods: {
    async handleFetch() {
      const city = this.cityInput.trim();
      if (!city) {
        this.errorMessage = 'Digite o nome de uma cidade.';
        return;
      }
      this.loading = true;
      this.errorMessage = null;
      try {
        const geoRes = await fetch(
          `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(city)}&count=1&language=pt&format=json`
        );
        const geo = await geoRes.json();
        const place = geo.results && geo.results[0];
        if (!place) {
          this.data = null;
          this.errorMessage = 'Cidade não encontrada. Verifique o nome e tente novamente.';
          return;
        }
        const wRes = await fetch(
          `https://api.open-meteo.com/v1/forecast?latitude=${place.latitude}&longitude=${place.longitude}&current=temperature_2m,weather_code,is_day&timezone=auto`
        );
        const weather = await wRes.json();
        const current = weather.current;
        const [description, icon] = WEATHER_CODES[current.weather_code] || ['condição desconhecida', '03'];
        this.data = {
          name: place.name,
          sys: { country: place.country_code || place.country },
          main: { temp: Math.round(current.temperature_2m * 10) / 10 },
          weather: [{ description, icon: icon + (current.is_day ? 'd' : 'n') }]
        };
      } catch (error) {
        console.error('Erro:', error);
        this.data = null;
        this.errorMessage = 'Erro ao obter dados. Tente novamente em instantes.';
      } finally {
        this.loading = false;
      }
    }
  }
};
</script>

<style scoped>
/* Base Reset */
*
{
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Poppins', sans-serif;
}

body
{
  color: #ecf0f1;
  height: 100vh;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  font-size: 16px;
  line-height: 1.5;
}

/* Container */
.container
{
  background-image: url('https://i.pinimg.com/originals/0c/96/7c/0c967c4af27aa805391e3be495936acd.png');
  background-size: cover;
  padding: 40px;
  border-radius: 12px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.6);
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  backdrop-filter: blur(10px);
}

h1
{
  color: #f39c12;
  /* Gold */
  font-size: 2.4rem;
  margin-bottom: 20px;
  font-weight: bold;
  text-transform: uppercase;
  letter-spacing: 2px;
}

/* Input Section */
.input-container
{
  display: flex;
  justify-content: center;
  margin-bottom: 30px;
}

.custom-input
{
  padding: 14px;
  font-size: 16px;
  border: 2px solid #f39c12;
  border-radius: 25px;
  margin-right: 12px;
  background-color: rgba(236, 240, 241, 0.6);
  color: #fff;
  transition: 0.3s ease-in-out;
  width: 220px;
}

.custom-input::placeholder
{
  color: rgba(255, 255, 255, 0.7);
}

.custom-input:focus
{
  outline: none;
  border-color: #e67e22;
  /* Orange */
}

.custom-button
{
  background-color: #e67e22;
  /* Orange */
  color: #fff;
  border: none;
  padding: 14px 28px;
  border-radius: 25px;
  cursor: pointer;
  font-size: 16px;
  transition: background-color 0.3s, transform 0.3s;
  display: flex;
  align-items: center;
}

.custom-button:hover
{
  background-color: #d35400;
  /* Darker Orange */
  transform: scale(1.05);
}

.custom-button span
{
  margin-right: 8px;
  font-weight: bold;
}

/* Error Message */
.error-message
{
  color: #e74c3c;
  /* Red */
  font-weight: bold;
  margin-top: 20px;
  text-align: center;
  font-size: 1.1rem;
}

/* API Response Section */
.responseApiContainer
{
  background-color: rgba(236, 240, 241, 0.7);
  color: #fff;
  padding: 25px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
  width: 100%;
  margin-top: 20px;
  text-align: left;
}

.responseApiContainer h2
{
  font-size: 1.8rem;
  margin-bottom: 15px;
  font-weight: 600;
}

.responseApiContainer hr
{
  border: 1px solid #fff;
  margin: 10px 0;
}

.responseApiContainer img
{
  max-width: 80px;
  margin-top: 15px;
  transition: transform 0.3s ease;
}

.responseApiContainer img:hover
{
  transform: scale(1.1);
}
</style>
