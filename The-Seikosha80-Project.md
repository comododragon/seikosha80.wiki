This is a personal project that has been going for a long time. Finally some progress has been achieved, and I decided to use this place as a quest log.

# Long story short

This is an electronic device used to sound like a "Westminster Quarters" clock. It uses a Real-Time Clock (RTC) device to wake up a microcontroller every 15 minutes. Then, the microcontroller (an ATMEGA) reads an SD card, and plays a chime respective to the time pointed by the RTC. That's it.

# Long story long

Now, for the whole story. My family always loved clocks. Like really, clocks everywhere and making lots of noises. My grandma had some clocks that she was very fond of. One of them was a Seiko wall clock that included a "Westminster Quarters" feature. That is, every 15 minutes the clock rings the current time, similar to the so-popular "Big Ben" in London. More info about the chimes [here](https://en.wikipedia.org/wiki/Westminster_Quarters).

<img src="https://github.com/comododragon/seikosha80/blob/main/wiki/seikoclock.jpeg?raw=true" alt="drawing" width="400"/>

My father bought two of those clocks. One was in our home since I was born, and the other one was with my grandmother. So, this clock really sounds like childhood to me.

Unfortunately, the clock starts to act strange after a couple of decades. Culprit is that its inner gears start to disintegrate due to age. My father's one was the first, back in 2005-ish. At the time, my father was able to order a new "Seikosha" movement that fitted perfectly. The chimes changed, however. But, it has been so long already that both the new and old chimes are nostalgic to me, but for different times of my life.

My grandma clock worked for a little longer, but then in 2015-ish it started to show its age as well. At first, the clock started to miss some of the quarters, or just play the wrong chimes in the wrong time. Then, it started to stay completely mute for months, and then suddenly start working again for a couple of weeks.

From 2019-ish onwards, it became completely mute. I knew that as soon I tried to open it for fixing, it would probably disintegrate in my hands. Instead of buying a new movement, I decided to take a different approach because I wanted to maintain the most-nostalgic chimes, since I knew that my grandma also enjoyed this one for the memories.

This was around 2021, a time I was messing around with some Arduinos. So, I decided to take on a personal project to build some sort of "Westminster Quarters" device that would play the same chimes as the original, but using a generic movement with pendulum. At least these movements are cheap and easily replaceable, so the clock part wouldn't be a concern anymore.

My first idea was to buy a clock movement that included 15-minutes chimes as in the original Seikosha. Then, I would "hack" the circuit to add my own chime device, Arduino powered. However, I couldn't easily find any clock movement with such functionality that was affordable. I decided then for the simplest clock movements that included a pendulum, and the chime device would need its own internal clock. Then, I would manually synchronize the clock movement with the chime device, and that would work sufficiently well for some months.

## Project constraints

I had some constraints in mind:

1. **Device has to be battery-powered.** This is a wall clock using battery, and it doesn't make much sense - in my mind - to add an electrical wire to the clock. So, this device would have to operate by battery;
2. **Device has to operate for months using normal non-rechargeable batteries.** I wanted to make this device serviceable by my grandmother, which was a pro on changing batteries from her clocks. This means no rechargeable batteries, since I know that my grandmother wouldn't know how to handle lithium cells properly. Also, I wanted this device to operate for several months, similar to the original clock movement;
3. **Use easy and affordable components.** All electronic components should be available on Arduino-hobbyist websites, or at most AliExpress. Stores like DigiKey, Mouser, etcetc. are out of question for me. First because most of times it doesn't make much sense to buy there as a hobbyist (in low volumes), and second because their shipping is quite expensive for a humble Brazilian resident.

# Extracting the chimes

The first part was to get these chimes. I couldn't find them on the internet. So, I decided to remove the failing movement from my grandma's clock, and try to make it work. In no time, some gears started to disintegrate, but after some fiddling, I was actually able to make it play the chimes. The internal mechanism had a metallic contact that rotated with time, and its position would connected different pads on the PCB. Below is a picture of these pads:

<img src="https://github.com/comododragon/seikosha80/blob/main/wiki/chimepads.jpeg?raw=true" alt="drawing" width="400"/>

These pads go directly to a mysterious chip, located below a black blob on the circuit board. After some fiddling, I was able to manually rotate the metallic contact gear and make all chimes play. I removed the speaker and connected the output directly to a 2.5mm audio jack, and hooked to an old PC. I was then able to record all chimes using Audacity:

<img src="https://github.com/comododragon/seikosha80/blob/main/wiki/chimeextract.jpeg?raw=true" alt="drawing" width="600"/>

Now, comes the real work: creating the device to play these chimes.

# First - abandoned - attempt (2021)

Back in 2021, I had some knowledge on Arduinos, more specifically I programmed the ATMega328P directly using C. However, I hadn't any experience with creating my own ATMega circuits. So, my experience was limited to off-the-shelf boards such as the Arduino Nano.

<img src="https://github.com/comododragon/seikosha80/blob/main/wiki/arduinonano.jpeg?raw=true" alt="drawing" width="400"/>

For the clock functionality, I decided to go with the DS3231 RTC. These are readily available on small boards for Arduino projects. They are cheap, accurate, and can operate at really low power levels. So, it was a perfect choice:

<img src="https://github.com/comododragon/seikosha80/blob/main/wiki/rtc.jpeg?raw=true" alt="drawing" width="400"/>

For the audio, I decided to go with the LM386 amplifier. Also available in small boards for hobbyists:

<img src="https://github.com/comododragon/seikosha80/blob/main/wiki/audio.jpeg?raw=true" alt="drawing" width="400"/>

The restriction of using off-the-shelf Arduino boards was a real problem. Although you can easily power an Arduino Nano using batteries, they wouldn't last long due to the linear regulator used in these boards. For the months-long autonomy that I wanted, we need power consumption to be in the microamps level.

I had some ideas at the time, for example to remove the linear regulator and power the board directly using unregulated power from batteries. But, I had some real problem by finding the suitable unregulated voltage range for all components (well, this is why you use a regulator...). I tried to find some really low-power regulators, but they were all unfit for one reason or another.

I also encountered another issue that I wasn't expecting: memory. Since I am not synthesising the chimes, I would store the WAV files. They would take at least a couple of MBs, even in low quality (Mono 8-bit 8kHz). This means I needed an external memory chip.

At the time, many challenges arised and I had other issues in my life to take care of (like a PhD). So, this project became quite abandoned for a couple of years, with the components taking dust on my table.

# Second attempt, finally a kickoff (2024-)