const apiKey = "b3a2f752730298eb9b4db730ff8d4c50";

async function getWeather() {

    const city = document.getElementById("cityInput").value;

    const error = document.getElementById("error");

    if (city === "") {
        error.innerHTML = "Please enter a city name";
        return;
    }

    try {

        const response = await fetch(
            `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}&units=metric`
        );

        if (!response.ok) {
            throw new Error();
        }

        const data = await response.json();
        console.log(data.weather[0].icon);

        document.getElementById("cityName").innerHTML =
            data.name;

        document.getElementById("temperature").innerHTML =
            `${Math.round(data.main.temp)}°C`;

        document.getElementById("condition").innerHTML =
            data.weather[0].main;

        document.getElementById("humidity").innerHTML =
            `${data.main.humidity}%`;

        document.getElementById("wind").innerHTML =
            `${data.wind.speed} km/h`;

        document.getElementById("icon").src =
            'https://openweathermap.org/img/wn/${data.weather[0].icon}@2x.png';

        document.getElementById("icon").style.display =
            "block";

        error.innerHTML = "";

    }
    catch {

        error.innerHTML =
            "City not found! Please enter a valid city.";

        document.getElementById("icon").style.display =
            "none";
    }
}