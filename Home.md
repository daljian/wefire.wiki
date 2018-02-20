Welcome to the wefire wiki!
Wefire is an ESP8266 based stateless REST interface that allows you to read and write IR signals.
It is based on https://github.com/markszabo/IRremoteESP8266

You would need a REST client (such as iftt.com webhoock or some local web page, phone etc). 
The intended usecase is to be able to control arbitrary devices that use IR through REST interface.

The code for this project is currently beeing prototyped, and is currently not submitted to the repository.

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
