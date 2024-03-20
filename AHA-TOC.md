### AHA Wiki Table of Contents ###

This website is for onboarding new students into the AHA project. The website describes how to use docker and the basic AHA application flow. To learn more about the project (people, publications, etc.) navigate to https://aha.stanford.edu/. 

[[AHA Wiki Table of Contents#Documentation]]

#### Development and Debugging

* **[[Docker Setup]]** for AHA development environment

* **[[AHA Git Tips]]**

* **[[CGRA Design Flow]]**

* **[[Waveform Debugging Tips]]**

* **[[Style Guide]]** for AHA repos


#### Hardware Architecture

* **[[Mem Tile]]**
-- An overview of the CGRA memory tile architecture.


#### Software Architecture

* **[[H2H Description]]**
-- Apps are written in the `Halide` language.<br/>
`Halide-to-Hardware` (H2H) automatically generates custom hardware for running the app.

* **[[Design files]]**
hold metadata used by tools in the design flow

* **[[Lake Repo Explain]]**
-- `Lake` is our DSL for generating memory tiles<br/>
<i>Should this maybe just be a pointer to Lake's README file?</i>

* **[[PnR]]**
-- The AHA place-and-route tool, for mapping apps onto our CGRA.

* **[[Garnet Daemon]]**
-- Use `garnet.py --daemon` for faster turnaround on dense-app PNR.


#### Documentation

* **[[How To Wiki]]** (yes please contribute to the wiki!)
* **[[Github Wiki vs. Github Pages]]** A discussion of the tradeoffs
