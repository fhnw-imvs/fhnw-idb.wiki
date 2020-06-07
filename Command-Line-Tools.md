# coap
## Install CoAP-CLI
* https://github.com/mcollina/coap-cli/<pre>
$ sudo npm install coap-cli -g</pre>
## Usage
* Get<pre>
$ coap get coap://coap.me/.well-known/core</pre>
* Post<pre>
$ coap post -p '...' coap://...</pre>
* Put<pre>
$ coap put -p '...' coap://...</pre>

# curl
## Install cURL
* https://curl.haxx.se > Download

## Usage
* Get<pre>
$ curl -v tmb.gr/hello.html</pre>
* Post text<pre>
$ curl -v --data 't=23' https://postb.in/...</pre>
* Post JSON<pre>
$ curl -v -H 'Content-Type: application/json' --data '{"t":23}' https://postb.in/...</pre>
* Put<pre>
$ curl -vX PUT --data 'hello' https://postb.in/...</pre>

## Resources
* https://curl.haxx.se/docs/manual.html
* https://curl.haxx.se/book.html

# mqtt
## Install MQTT.js CLI
* https://github.com/mqttjs/MQTT.js<pre>
$ sudo npm install mqtt -g</pre>
## Usage
* Publish <pre>
$ mqtt pub -t 'mytopic' -h 'test.mosquitto.org' -m 'Hello, world!'</pre>
* Subscribe <pre>
$ mqtt sub -t 'mytopic' -h 'test.mosquitto.org'</pre>