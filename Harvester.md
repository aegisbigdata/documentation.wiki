# Introduction

The Harvester is small tool for uploading and processing data to the AEGIS platform from various sources. You find it here: https://platform.aegis-bigdata.eu/hopsworks-api/harvester

![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/harvester/main.png)

## Simple File Upload

- A simple file upload can be orchestrated by drag and drop the modules "Dataset Upload" and "AEGIS Export" to the canvas. The input fields need to filled accordingly. By clicking on "RUN NOW" the harvesting pipe is initiated and the file is uploaded to the AEGIS platform:


![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/harvester/file-upload.png)

## OpenWeatherMap

- The harvester can easily retrieve data from OpenWeatherMap (https://openweathermap.org/). You just need an account and an API key from OpenWeatherMap. Drag and drop the modules "Open Weather Map" and "AEGIS Export" to the canvas. The input fields need to filled accordingly: 

![](https://raw.githubusercontent.com/aegisbigdata/documentation/master/tutorials/harvester/owm.png)

## Saving and Loading Harvesting Pipes

- A orchestrated pipe can be secured by clicking on "Download" and storing the downloaded JSON file
- A pipe can be restored by uploading the JSON file again
