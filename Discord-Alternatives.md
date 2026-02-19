# Overview of Discord Alternatives
Please note that some may be excluded because the authors don't consider them to be worthy options, and others because we don't know about them.
Also note that a lot of this is very opinionated.

Last update: 2026-02-16

## Matrix

### What?
A federated open-source protocol for decentralized chat that other organizations then build servers and clients on, with Element being the most prominent of them.

### Who?
Matrix.org Foundation and/or Element - this is complicated. 
Element was formed and is controlled by Matrix's founders, and is a for-profit open source company vs. the Matrix.org Foundation CIC. 
Element's development constitutes a majority of the development in Matrix and maintains the Matrix.org homeserver. 
A number of European public and national organisations use Element deployments. 

### Why?
* Open-source federated communication protocol, used by large organisations. 
* Significant open-source community development
* Different homeserver software available (this author uses tuwunel, a Swiss government-sponsored project). 
* Fairly mature - lots of features are available with the right setup, such as voice and video calls. 
* Bridging software available to allow people to migrate while not losing members of communities (avoiding 'switching costs' - (see any of Cory Doctorow's articles on the topic)[https://pluralistic.net/2026/01/30/zucksauce/])
  * Bridging tools can also backfill messages, allowing for a more seamless migration. 
* Several mature clients available. 

### Why not?
* Can be difficult to set up - different homeserver software allows for different types of deployment (Docker, Kubernetes, native-only). 
* Some homeservers (Synapse in particular) are known to be resource-intensive. 
* May require self-hosting for some setups, with some features. 

### Where?
[Main project](https://matrix.org/)

[Element](https://element.io/en)

[tuwunel](https://matrix-construct.github.io/tuwunel/)

[Matrix list of Discord bridges](https://matrix.org/ecosystem/bridges/discord/)

[mautrix discord bridge](https://github.com/mautrix/discord)

## Fluxer

### What?
Largely a discord clone, fully open-source and promising seamless self-hosting support

### Who?
Fluxer AB is a Swedish company registered in July 2025, with one principal director. 

### Why?
* Discord clone with active development
* Swedish freemium main instance
* Commitment to self-hosting with full feature parity (in progress)
  * Federation in development
* Fairly clear organisational priorities re: funding, sustainability, keen to avoid VC funding and selling shares
  * Plan for emerging creator monetisation features (à la Patreon access)
* AGPLv3 licensed without self-hosting licensing restrictions
* Voice/video support. 
* Arguably a why/why not: uses LLMs to assist contributions, but has a clear policy on responsibility for work product and restriction to areas where the developer is experienced. 
* Clear articulation of feature planning, planning out organisational sustainability, design philosophy. 

### Why not?
* Self-hosting not yet available
* No public plan (yet) for bridging
* Some issues with stability recently (a wave of new users probably hasn't helped)
* No E2EE (not yet planned - complex and would require outside support)
* No native mobile app at present

### Where?
[Here](https://fluxer.app/)

[Blog](https://blog.fluxer.app/)

## Stoat (formerly Revolt)

### What?
Discord clone, but a lot of the reasons you'd use it instead of Discord don't work (yet)

### Who?
Revolt Platforms Ltd, a London-based private limited company registered in February 2025 with 1 director, using a common proxy address. No open financial information. 
This director is also listed as Data Protection Officer for Revolt; this appears to be largely a one-person operation on the corporate end. 

Development: a number of contributors have made commits on GitHub for some time now. 

### Why?
* Fairly functional Discord clone. 
* Current active development. 
* Available on different platforms. 
* Some necessary features such as calls available now. 

### Why not?
* None of their contact emails were contactable (attempted January 2025). 
* Business case unclear - how will they maintain infrastructure, remain solvent, or turn a profit?
  * Unclear how/when they will have to develop monetisation to cover basic costs + userbase appears hostile to any monetisation. 
  * Lack of organisational resilience. 
* Website has sections that appear somewhat... young and attempting to appeal as being 'hip'. 
* Issues with notifications, voice calls, lacks screensharing and video. 

### Where?
[Here](https://stoat.chat/)

## Root

### What?
Discord clone with emphasis on being a community-centric platform. Fully centralized and does not allow 18+ content.

### Who?


### Why?


### Why not?


### Where?
[Here](https://rootapp.com/)

## TeamSpeak

### What?
Classic voice-centric platform getting a full redesign with TS6. Primarily self-hosted.

### Who?
California-based company. 

### Why?
* Voice-first - focused on voice communication support. 
* Long history of development - since 2001. 

### Why not?
* Very, very limited licensing - non-profit license no longer available for TS6. 
* TS6/7 in development hell(?)
* Proprietary and closed-source. 
* Requires self-hosting license. 
* Requires self-hosting or paying for potentially very costly managed hosting/VPS. 

### Where?
[Here](https://www.teamspeak.com/)

## Rocket.chat

### What?
Hybrid of Discord and Slack, very commercial product. Can be self-hosted.

### Who?


### Why?


### Why not?


### Where?
[Here](https://rocket.chat/)

## Spacebar Chat

### What?
A full reverse-engineer effort of Discord with a focus on enabling additional functionality and decentralization while retaining as much compatibility with Discord as possible.

### Who?


### Why?
* Goal of feature parity with Discord. 
* Decentralisation - self-hosting possible. 

### Why not?
* No official client software. 
* Fermi (unofficial client) does not appear to be able to connect to self-hosted instances (tested January 2025). 

### Where?
[Here](https://spacebar.chat/)