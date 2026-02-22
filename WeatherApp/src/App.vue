<script>
import axios from 'axios'
export default {
  data() {
      return {
        city:"",
        error: "",
        info: null
      }
  },
  computed: {
    cityName() {
      return "''" +  this.city + "''"
    },
    showTemp() {
      return "Температура: " + this.info.main.temp
    },
    showFeelsLike() {
      return "Ощущается как: " + this.info.main.feels_like
    },
    showMinTemp() {
      return "Минимальная температура: " + this.info.main.temp_min
    },
    showMaxTemp() {
      return "Максимальная температура: " + this.info.main.temp_max
    },
  },
  methods: {
    getWeather() {
      if(this.city.trim().length < 2) {
        this.error = "Нужно название более одного символа:)"
        return false
      }

      this.error = ""

      axios.get(`https://api.openweathermap.org/data/2.5/weather?q=${this.city}&units=metric&appid=83a4c7ca719deb3edd1b7a3a66bb9f92`)
        .then(res => (this.info = res.data))
    }
  }
}
</script>

<template>
<div class="wrapper">
  <h1>Погодное приложение</h1>
  <p>Узнать погоду в {{ city  == "" ? "вашем городе" : cityName }}</p>
  <input type="text" v-model="city" placeholder="Введите город">
  <button v-if="city != ''" @click="getWeather()">Получить погоду</button>
  <button disabled v-else>Введите название города</button>
  <p class="error">{{ error }}</p>
  <div v-if="info != null">
  <p >{{ showTemp}}°C</p>
  <p >{{ showFeelsLike}}°C</p>
  <p >{{ showMinTemp}}°C</p>
  <p >{{ showMaxTemp}}°C</p>
  </div>
</div>
</template>

<style>
.wrapper {
  width: 900px;
  height: 500px;
  border-radius: 50px;
  padding: 20px;
  background:#400153;
  text-align: center;
  color: #ffffff;
}

.wrapper h1 {
  margin-top:50px ;
  color: violet;
}

.wrapper p {
margin-top: 20px;
color: violet;
}

.wrapper input {
  margin-top: 30px;
  background: transparent;
  border: 0;
  border-bottom: 2px solid #110813;
  color: #fcfcfc;
  font-size: 14px;
  padding: 5px 8px;
  outline: none;
  transition: 500ms ease;
}

.wrapper input:focus {
  border-bottom-color: #6e2d7d;
}

.wrapper input:hover {
  box-shadow: 5px 5px 10px black;;
}

.wrapper button {
  background: #e000fd;
  color: #fff;
  border-radius: 10px;
  border: 2px solid #b001d3;
  padding: 10px 15px;
  margin-left:20px;
  cursor: pointer;
  transition: transform 500ms ease;
}

.wrapper button:hover {
  transform: scale(1.1) translateY(-5px);
}

.wrapper button:disabled {
  background: #3c0053;
  cursor: not-allowed;
}

.error {
  color: #d03939;
}

.wrapper:hover {
  box-shadow: 5px 5px 30px 5px violet;
}
</style>


