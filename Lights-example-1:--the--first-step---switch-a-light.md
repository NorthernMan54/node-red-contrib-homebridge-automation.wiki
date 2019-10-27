# Objective
You set everything up, you open the Node-RED editor, you look at a blank page and you have no idea what to do next. As first step the most simple automation: switch a light on and off.

## Events
Homekit, Homebridge and Node-RED are event-driven tools. They define a situation, a model of reality. Nothing happens until an event occurs. When an event occurs the node-red flows determine a reaction and node-red can send instructions to Homebridge accessories accordingly.

What you see is the Node-RED editor in a browser window. Behind there, invisible is the Node-RED server. Each time that you 'deploy' a flow, that flow gets sent to that server and it is that server that watches if any of the defined events occur. The Node-RED editor is only necessary to edit the flows; you can close it when you are done with modelling.

Homebridge and Node-RED reside on a server that is always on; In this case - as in the majority of Homebridge/Node-RED instances - a Raspberry Pi SBC (single board computer) is used.