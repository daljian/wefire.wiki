Welcome to the wefire wiki!

![wefire temp logo](https://lh3.googleusercontent.com/TWnOHod_YcGcSfjejzfiuf71CD-KvpO8-Dtjrxt35F4jPSfAfWsBtxxL-YuO_gA-qSNBJFfSIMRqeIzI_LHKJyF1bsgFxrmwSfSkzhoLartyB5XndX_5qWxLmyAHvG8xA6FsvuFu4PV7g0iSmGumsRrEIFcry_p9lPFhDTPXjxzi_eSfk4jWbbY__gGqCrqWP9uyO0JVudsX0D7HvqEXzx__i1n0HBCDb1MMKfWCYg16cN8kngyVtp0gdGV0Ie_K6z9tS8yRjIxIVbOg3x90TfSWGMdn1WrEbeZdJ_Z2nZ3DK-EAo4ywV52PWfIuqBGiBssT1JsA4STDWVpnXZ5sQcsC5fWpG4I0YXv8dFcDBJEJ2_WZcg6vz_N3uS-kxFE-gTKtrGZtNHkHwT4DGJc9fh-KXpSKAnCNVl3czixMU9GDUBRz8tT9VaFYnSKpN0CdhiKDAl7FZmPncsFU4MPAJOhdadefNTd7_8LwbyK7oaWK5nCix8zXKnEu9Rvckl3_ZsTTmrHMckiXgh06UAh94RiMvZv9YHcyZEhSNW1e-oflpCcakCyfr936f8s4cLYzowZNqkmPaRZTCdWmymM5Qt9SdVzJDniUQhLeC3TG=w300-h225-no)

Wefire is an ESP8266 based stateless REST interface that allows you to read and write IR signals.
It is based on https://github.com/markszabo/IRremoteESP8266

You need a REST client (such as iftt.com webhook or some local web page, phone etc) to interact with the REST interface. 
The intended usecase is to be able to control arbitrary IR controlled devices through REST interface (eg TV sets, heaters etc).

The code for this project is currently beeing prototyped, and is not yet submitted to the repository.

Current features being worked on are described below. 
Future potential features is listed in bullets here:
* scenes (build a chain of signals, supporting pause times. eg; tv-on; wait 2s; tv-source-hdmi)
* scheduleOnce (schedule a scene or signal to trigger some time in the future)
* schedule (schedule a scene or signal to trigger at a given time, and repeate based on calendar entities - eg daily, weekly etc)
* Reference android application that can be used to demonstrate the REST interface. 
* Create User guide how to use the REST interface via ifttt.com

# Read IR signal
1. make a GET request to: GET http://192.168.1.42:5681/ir/read
2. point your remote towards the IR receiver and hit the desired button
3. application/json content will be returned from server, example below.
```json
{
  "irdata":{
    "code":{
      "encoding":"RC5",
      "codeHex":"50"
    },
    "timings":{
      "rawSize":21,
      "rawData":[
        898,
        -886,
        1778,
        -884,
        892,
        -884,
        894,
        -888,
        888,
        -902,
        872,
        -1762,
        1790,
        -1764,
        1788,
        -886,
        892,
        -886,
        892,
        -886,
        890
      ]
    },
    "raw":{
      "rawSize":21,
      "raw":[
        898,
        886,
        1778,
        884,
        892,
        884,
        894,
        888,
        888,
        902,
        872,
        1762,
        1790,
        1764,
        1788,
        886,
        892,
        886,
        892,
        886,
        890
      ],
      "addressHex":"1",
      "commandHex":"10",
      "dataHex":"50"
    }
  }
}
```
# Write IR signal using code
1. make a POST request to: http://192.168.1.42:5681/ir/write/code
```json
{
  "irdata":{
    "code":{
      "encoding":"RC5",
      "codeHex":"50"
    }
}
```
# Write IR signal using raw data
1. make a POST request to: http://192.168.1.42:5681/ir/write/raw
```json
{
  "irdata":{
    "raw":{
      "rawSize":21,
      "raw":[
        898,
        886,
        1778,
        884,
        892,
        884,
        894,
        888,
        888,
        902,
        872,
        1762,
        1790,
        1764,
        1788,
        886,
        892,
        886,
        892,
        886,
        890
      ],
      "addressHex":"1",
      "commandHex":"10",
      "dataHex":"50"
    }
  }
}
```
