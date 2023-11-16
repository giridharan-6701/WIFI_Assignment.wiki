# Analyzing various Wi-Fi Traffic and performing wardriving

## Capture various Wi-Fi traffic as per the below instructions:

## Analyse the given parameters for each of the traffic files captured.

### a. Open Wi-Fi (No Password) - Personal
a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.

c. After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.

d. Analyse the difference between key exchanges in wpa2 and wpa3.

e. Capture other devices' traffic in open Wi-Fi and try to find its risks.

f. Mark your observations on the difference between wpa2 personal and wpa2 enterprise on the protocol level using the traffic captured.

g. Add your further observations on the traffic that can lead to a leak of sensitive information from this captured traffic.

### b. Wi-Fi with WPA2 – Personal (As an insider)

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

`Beacon`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/bc26e629-ee33-4052-9258-9f9e2cb11083)


`Probe Request`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/9965fc84-135b-40fb-a2be-8a719aa70ed9)

`Probe Response`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/daa4a52d-7529-4be2-a311-bfd46bfa0c31)

`Authentication Request`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/d0b314c4-34ed-44d9-8459-3e11787f36e8)

`Authentication Response`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/62089424-a2b5-4a2d-b6bd-4323207d9d7e)

`Association Request`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/892472eb-e1d2-4272-ac4c-220f5dd57623)

`Association Response`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/899905cc-cf5c-4d3e-b2ee-db07d0da70f1)

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/f8df86b6-ef8b-4b87-9fd1-4d4b12fb11fd)

### c. Wi-Fi with WPA2 – Personal (As an outsider) 

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process.

As we are an outsider we will not be able to capture the handshake process.

c. After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.

`Beacon Frame`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/20638b32-c3cf-4a32-a838-bbf0cc153066)

`Probe Request`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/d09ce09e-6c3e-4aac-9973-1a71dac841b6)

`Probe Response`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/eb65546d-5717-409c-8c13-b668545683af)

`Acknowledgement`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/b2b54fd3-af0a-4fce-836d-db1e6b8adb2a)

### d. Wi-Fi with WPA3 – Personal

d. Analyse the difference between key exchanges in wpa2 and wpa3.

I am unable to capture the WPA3 Wifi as an insider. Comparing with the WPA2 PCAP file, we could observe that instead of Beacon Frame, Probe Request, and Probe Response, in WPA3 there are Clear-to-Send, Request-to-Send, Acknowledgement, and Data involved in the 802.11 packets.

### e. Wi-Fi with WPA2 – Enterprise

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.

`Beacon Frame`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/f306905c-4874-4ef4-83a4-963ae7db0c3d)

`Probe Response`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/19377407-e8b8-454f-85fd-0e2368e12ff8)

`Acknowledgement`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/2a0fd26e-b1e6-43f1-8530-9ca5a08441d3)

`Authentication`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/494de588-88d8-4115-8420-39d32968f026)

`Request Identity`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/0cdfae4e-85b5-4eff-a7bd-8301101b35a4)

`Response Identity`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/94861b7d-676f-4440-9585-145769491eea)

`4 way Handshake`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/6f5ac9a6-15db-4a5e-95f5-559ad1143329)

`Start`

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/cb19b282-0aef-4b47-87ee-9ffc603be766)

f. Mark your observations on the difference between wpa2 personal and wpa2 enterprise on the protocol level using the traffic captured.

The main difference between WPA2-Personal and WPA2-Enterprise is the credentials that are used.

### Perform wardriving using Wigile (Mobile application) and record your observations on various technical and sensitive details related to Wi-Fi which are available public.

We are able to see the latitude and longitude location of the Access Point. We are also able to see the Channel in which the Access Point is broadcasting the beacons. We are able to see the AuthMode and MAC address of the Access Point. The KML file was imported to Google Earth and the location of the different access points were seen in the map.

![image](https://github.com/giridharan-6701/WIFI_Assignment/assets/94190302/78b5de28-458c-4a05-8eec-849322e38fb4)




