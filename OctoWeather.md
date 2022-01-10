OctoWeather is a Personal Weather Station app inspired by [OctoPrint]. You will be able to connect your own weather sensors to the application and be view the weather from your phone.

OctoWeather will separate development into the backend and frontend. The backend will be written in Python + [Django Rest Framework][rest_framework]. The frontend will be written in javascript + Vue. 

## Backend Requirements

* Create an API for a sensor driver
* Create a dummy sensor driver
* Create model(s) to store weather data
* Create a ReST API for the frontend to use

### Sensor Driver Information

We can use Django's App system to load a sensor driver app that connects the hardware sensors of the device to our application. This system will allow for any hardware to work with our software as well as allow for dummy drivers for us to use while in development.

## Frontend Requirements

* Design a layout for the web-app
* Determine requirements for the ReST API
* Implement the ReST API

[OctoPrint]: https://octoprint.org/
[rest_framework]: https://www.django-rest-framework.org/