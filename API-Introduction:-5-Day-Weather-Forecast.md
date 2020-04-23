**Description:**

The API used in this project will return a file in XML or JSON format. 
You can search weather forecast for 5 days with data every 3 hours by city name/city ID/Geographic Coordinates/ZIP Code.

Example of West Lafayette weather in 5 days with every 3 hours being recorded:
> http://api.openweathermap.org/data/2.5/forecast?zip=47906,us&appid=2d2179e0ac9680ea504b01d61da6ba23&mode=json

**API Call By City**

**`api.openweathermap.org/data/2.5/forecast?q={city name}&appid={your api key}`**

'**q**' city name, state and and country code divided by comma, use ISO 3166 country codes. You can specify the parameter not only in English. In this case, the API response should be returned in the same language as the language of requested location name if the location is in our predefined list of more than 200,000 locations.


