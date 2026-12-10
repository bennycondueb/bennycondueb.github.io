---

title: BFMC challenge n. 1, Introduction
permalink: /_pages/blog/2026_12_09_bmfc_challenge_first_post/ 
layout: single
author_profile: true
toc: true
toc_sticky: true

---

## Introduction

I wanted to take some time and describe a particular extra-curricular activity
that I'm doing alongside Fourat Azzouz, Alessio Cammarata, and Francesco Federico.  
That is, the **BFMC Challenge**, i.e. **Bosch Future Mobility Challenge**.  
Let's say that the tone of this (and hopefully future) article is going to be very relaxed.
Let's dive into it.

### What is the BFMC Challenge?

[Competition Website](https://boschfuturemobility.com)  
The **Bosch Future Mobility Challenge** is a University-level competition on autonomous driving.  
The scope is to make a 1:10 car, equipped with a Raspberry Pi 5, a STM Nucleo, an electric motor and steering,
drive by itself in a realistic track, following road signs, traffic lights, zebra crossings, overtakes, and so on.
Teams register for the challenge, undergo an initial selection, and of those roughly 80 teams selected,
20 teams will go to the finals in Cluj-Napoca, Romania, to compete for first place.
Looks pretty cool, innit?

### How did you join it?

Team registration for the 2026/2027 edition closed on the 31st of October.  
On the 28th of October, Alessio texts me saying  
*"Yo, this looks cool, I would like to do it, if you are in we can make a team"*
and attaches the link to the Competition.  
We discuss a little bit about the bureaucracy, as we needed an Academic Mentor, a minimum number
of people and so on. By the 30th we were registered, call that *Fast Lane*.  
Sometimes, knowing a lot of people can be beneficial.

## The Team: Fast&Toret-TO

{% include figure popup=true image_path="/assets/images/fast_toret_to_team_picture.jpg" alt="Team Picture of the Fast & Toret-TO Team" caption="Our Team Picture" %}

The team is made by 4 Students (previously mentioned in the Introduction) and an Academic Mentor.

**Team Name**: *Fast & Toret-TO*, playing on Turin's *Toret*, the little fountains with the bull spitting water,
present in all the city, *Fast & Furious*, the movie saga, and *TO*, the acronym for the City of Turin.  
Deeper than you thought, uh?

**Academic Mentor**: Dr. Luis Castellanos, Researcher in the DIMEAS department for ADAS and Autonomous Driving.  
Me and Alessio have known him for the past 2 years, and words cannot express the sincere gratitude towards
him and his impact on our Formula Student journey.  
Luis also works with Dr. Eugenio Tramacere (he will be mentioned in future articles, trust me), whose
PhD Thesis was on Autonomous Driving for 1:10 Cars, using Cameras. Guess what we are using in the BFMC...

**Alessio Cammarata**: Me and Alessio have known eachother since our *freshmen* year, working together
in SCD, *Squadra Corse Driverless*.  
We've spent countless hours working together, one on the opposite
side of the office desk, doing our own thing, and interrupting the other when something was not correct.
We've participated in FSA ATA 2025 together, slept in the same tent as my city boy brain couldn't phantom how to set up one,
and I can keep on listing things.  
I trust Alessio with an open IDE like few other people. He knows his stuff.

**Fourat Azzouz**: *"my addition"* to the Team as he joined after I proposed the challenge to him.  
We've been colleagues since first year, and Fourat is the Academic Beast. His average is the highest I've
ever witnessed with my own eyes for a PoliTO student.  
He likes to apply his knowledge to real stuff, and he decided to take on the challenge for this exact reason.  
I have good feelings about his impact.

**Francesco Federico**: *"Alessio's addition"*, as he's the one who "found" him and asked to take part into the project.  
Francesco is the only one actually holding a Degree between the 4 of us, and he worked for 2 years
in the Electronics Department of Salento Racing Team, UniSalento's FSAE Team.  
He has worked on real cars, real voltages, and is now studying *Big Data & AI*.  
He probably has the biggest knowledge pool among us and having someone **senior** (or *unc*, if you prefer) is
necessary to have another POV on the problem we are facing.  
I like his attitude.  

**Roles**: I hate bureaucracy but it's necessary, and the Team needed a *Team Leader*.
After a *kind* suggestion from Alessio, I decided to take that role.  
Practically, I'll just be the PowerPoint guy when there's strictly the need to have PowerPoint.  
Realistically, we are all on the same page, just with different labels.

## What Happened

{% include figure popup=true image_path="/assets/images/bfmc_image_desk_first_day.jpeg" alt="Picture of our Desk during our work" caption="Our desk 1 hour in" %}

*Note: all of this happened on Sunday, 2026/12/06*  
Our day started around 10:00 and finished around 19:00.  
The objective was simple: **finish the first Project Status 1**, our first real deadline.  
Sounds easier said than done as the camera was not capturing any image.  
We tried them all, changing the position, connections, I/O checks with the Raspberry, nothing.
Then we take a closer look, and a pin is broken. That explained why the Raspberry recognized the
connection but not the camera, as it couldn't turn.  
This realization arrived at **18:30**.  
In the 8 hours in the middle, the following happened:

- Connected to the car via the provided code, moved it around
- SSH'd into the Raspberry
- Recognizing the software in the Raspberry was not the same we were provided
- Try to Flash again the Raspberry
- The car turns off because the battery is dead
- The charger is not the right charger, so we need to power the car through a power suplly
- No XT90 connectors lying around, we powered it up with crocodiles...
- The car is on, but we didn't flash the Raspberry yet
- Flash it twice, no Wi-Fi configuration
- For the third flash, add the country code, otherwise the Wi-Fi won't work
- Wi-Fi finally worked
- Static IP configuration for Ethernet and SSH access, new funny password
- Updated software configured
- We are back at the start

The definition of shenanigans applies pretty well to this day.  
The Marshall in the background is one of my most affectionate companions.
We listened to a LOT of rock that day.  
I have a good feeling about this project.  
Benedetto.  
*Ad Maiora*
