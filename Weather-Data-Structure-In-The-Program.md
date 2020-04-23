# Description:
The following is the designed data structure used in the program, the data are parsed from the API returned JSON file, not all the data from the JSON file were being used.
# Content:
## Overall Structure
* day_#
  * date
    * year
    * month
    * day
    * day of the week
  * time_period
    * temperatureCondition
      * temperature
      * feels_like(temperature)
      * temp_min
      * temp_max
      * humidity
      * weather
      * clouds
    * wind
      * speed
      * deg
    * rain
      * volume_3hr
  * next_day
## Specific Structure
### structure of _day_#_
* day_#
  * date
  * time_period
  * next_day
### structure of _date_
* date
  * year
  * month
  * day
  * day of the week
### structure of _timePeriod_
* time_period
  * temperatureCondition
  * weather
  * clouds
  * wind
  * rain
### structure of _temperatureCondition_
* temperatureCondition
  * temperature
  * feels_like(temperature)
  * temp_min
  * temp_max
  * humidity
### structure of _wind_
 * wind
   * speed
   * deg
### structure of _rain_
 * rain
   * volume_3hr

