Welcome to the wefire wiki!

![wefire temp logo](https://lh3.googleusercontent.com/sUrfcUETIIQY1I3YnlnCSUb1KTxxVV8hEn11E2VfpmUJ_H9uWZ_h-VyO5cZ3Cjp1zOLfK5USxBR9phagx26lLYpkXN2KPq4v0ZqqMPEZ6_cyoP7TpzB-NRg3lXYUwRVLGUzOVTf9jXr90e-qaX6p9dQwI-NjNfmG4VGXBpvCCW1bAhMPW9ED_qxFAKAMQOetp-kiqr9ARoFXVXvupkz-hmoePyTLAjhWWIGQ8oDLXpxlK8xer-1Ij5j4OaLo26Qg1RL1j_xQdbKWMxaE9r6GPMWBANmQDX0RBBoyXgK4q9SAU-nsz5s-aEYB5l6rJP0SoybVKovRAFeIrsEYLMe2MTjpNnmaam4LOvzZY8QdjlxBxTXy_saLS-egDs8XgtkRM0XwdayucbOupCbi_Ah8Ec-68kVqmfFTlG6GCH7cHXkRwdMBl98mqXmfyYZeq4ebo36Inu0WKHCIxvMMh63VptDruDxyx-drv2ADlfwMDnJkgJHALZocQWAFZHitxGWUC18V287rrus00kEgnUPelvAUcYJsfKzpBLe_0W7Rt-aYxRr_NJ2MSZYq1uVbf1gl8RqdxtUBvKodPQFFsB1crYZ5PiDWabbSp-SmBZPX=w300-h225-no)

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
