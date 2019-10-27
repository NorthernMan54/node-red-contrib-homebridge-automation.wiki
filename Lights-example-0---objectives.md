# Background
I am an absolute beginner and I find node-red + homebridge a steep learning curve.
I will give some examples in this wiki pages as I go along and build my solution to help other newbies to make their first steps easier. These pages presume that you have a working installation of homebridge, node-red and the node-red-contrib-homebridge-automation component.

So bear with me and let us have some fun with node-red.

## The Situation
This is about controlling lighting for a professional seeing customers by appointment in his office. The office has and entrance hall, the appointments room and exterior parking space.
Lighting is as follows:
1. Exterior parking: A lamppost, switched by a wall switch at the front door.
2. Entrance hall: 3 ceiling lights, switched by 2-gang wall switches at the front door and the appointments room door
3. Appointments room: 6 ceiling lights. These are IKEA Tradfri; they can be switched, dimmed and the color temperature can be between cool and warm white. They are controlled by an IKEA controller.

## Lighting scenes
1. Morning (before sunrise). Hall lights on, Room lights at 100% and normal white, Exterior lights on.
2. Day. Hall lights on, Room lights at 100% and normal white, Exterior lights off.
3. Night (after sunset). Hall lights on, Room lights at 75% and warm white, Exterior lights on.

## Homebridge components
It is necessary to check if there are appointments as well as the sun's position to control the lighting scenes appropriately.

Appointments are held in a Apple iCloud Calendar.
'homebridge-calendar' monitors this calendar and fakes a contact sensor that is open when there is an on-going event and closed when not.'homebridge-automation-calendar' fakes action sensor holding enumerated values about the sunrise position. One value is 'Timeoftheday'.
'Timeoftheday' is on one of these values: 1 (Dawn), 2 (Sunrise), 3 (Daylight), 4 (Sunset), 5 (Dusk), 6 (Night).

Do we have appointments. This is done with homebridge-calendar, building a ‘fake’ contact sensor, that is normally closed and ‘open’ when we have appointments.
Do we have ‘before sunrise’, ‘during daylight’ or ‘after sunset’. This is done with homebridge-automation-calendar; this accessory produces a 2 for sunrise, a 3 for daylight and a 4 for sunset.
Appointments (trigger) can start and end before, during or after daylight (condition).
The sun’s position (trigger) can change during appointments (condition).

There are 3 scenes to set:
= Morning: exterior lights on and normal white interior lights.
= Day: exterior lights off and normal withe interior lights.
= Night: exterior lights on and warm white interior lights.

I build this in Homekit/Homebridge with 6 automations:
1 = Start of agenda (trigger) before sunrise (condition): set scene ‘morning’
2 = Start of agenda (trigger) during daylight (condition): set scene ‘day’
3 = Start of agenda (trigger) after sunset (condition): set scene ‘night’
4 = Sunrise to daylight (trigger) during agenda (condition): set scene ‘day’
5 = Daylight to sunset (trigger) during agenda (condition): set scene ‘night’
6 = End of agenda: all off

However, using an iPad does not work well as automations do not fire reliably.

I can now do the trigger bit in node-red but I always need a condition as well.
My questions:
1 = How do I use the hb-status node to retrieve status?
2 = Does the hb-status node get updated so that the sun’s position and agenda ‘open’ or ‘close’ are correct over the course of the day?

I hope I made the objective clear and all help is appreciated.
Regards, ahartman, belgium

# Prerequisites

# Objective