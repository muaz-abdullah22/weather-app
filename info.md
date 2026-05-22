for API.go to the open weather app site..then create account then copy API hten goes to API section then goes to current weather data and in that section goes to the section of "Built-in API request by city name" and copy 1 code then replace city with city name and api with your copied API

To add temperature in degree we need to add "&units=metric" at the end of url i.e is given below:(by default it is in standard units)
"https://api.openweathermap.org/data/2.5/weather?q=london&appid=6513a9574659a9033b2ba7ae4affe34c"

now in this URL..when we change city name then temperature will also be changed in JSON file..


"""""""""""""""Extra knowledge"""""""""""""""""""""":
Without .json(), the response is just plain text, and you cannot access properties easily.

.json() gives us a usable object that JavaScript can work with.

response.json() reads that text and converts it into a JavaScript object.

const data = await response.json();


Now data is a real JS object.

You can access values using dot notation:

console.log(data.name);       // "London"
console.log(data.main.temp);  // 18.5
console.log(data.wind.speed); // 5


response.json() → opens the envelope and reads the letter

data → the letter content you can use

var data = await response.json();
response.json() converts the API response (JSON text) into a JavaScript object.

data is the variable that stores this object.

✅ So data is a JavaScript object containing all the weather information for the city.

