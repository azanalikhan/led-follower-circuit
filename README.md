<h1 align="center">🔵 LED Follower Circuit</h1>
<h3 align="center">Using 555 Timer & CD4017 Counter</h3>

<p align="center">
  A simple and efficient LED chaser circuit that creates a smooth running light effect.
</p>

<hr>

<h2>📌 Overview</h2>
<p>
This project demonstrates an <b>LED Follower (LED Chaser) Circuit</b> using the <b>NE555 Timer IC</b> and the <b>CD4017 Decade Counter</b>.
The LEDs turn ON sequentially, producing a flowing light pattern commonly used in decorative and signaling applications.
</p>

<hr>

<h2>⚙️ Components Used</h2>
<ul>
  <li>NE555 Timer IC</li>
  <li>CD4017 Decade Counter IC</li>
  <li>LEDs</li>
  <li>Resistors</li>
  <li>Capacitor (Timing Control)</li>
  <li>Power Supply</li>
</ul>

<hr>

<h2>🛠 Tools & Software</h2>
<ul>
  <li>KiCad – PCB & Schematic Design</li>
  <li>Proteus – Circuit Simulation</li>
</ul>

<hr>

<h2>🔌 Working Principle</h2>
<p>
The <b>555 Timer</b> operates in <b>Astable Mode</b> to generate continuous clock pulses.
These pulses are fed into the <b>CD4017 Counter</b>, which activates its output pins (Q0–Q9) sequentially.
Each output is connected to an LED, resulting in a <b>running light (chaser) effect</b>.
</p>

<hr>

<h2>📂 Project Structure</h2>
<pre>
led-follower-circuit/
│
├── kicad/      → KiCad design files
├── gerber/     → PCB manufacturing files (.gbr, .drl)
├── proteus/    → Simulation files
├── images/     → Project images
└── README.md
</pre>

<hr>

<h2>🖼 Preview</h2>
<p><i>Add your images here:</i></p>

<p align="center">
  <img src="images/circuit.png" width="400"/>
  <img src="images/pcb.png" width="400"/>
</p>

<hr>

<h2>🚀 Applications</h2>
<ul>
  <li>Decorative lighting</li>
  <li>LED chaser effects</li>
  <li>Signal indicators</li>
  <li>Educational electronics projects</li>
</ul>

<hr>

<h2>🔧 Future Improvements</h2>
<ul>
  <li>Add speed control (potentiometer)</li>
  <li>Increase number of LEDs</li>
  <li>Microcontroller-based version</li>
  <li>Sound reactive LEDs</li>
</ul>

<hr>

<h2>📎 Notes</h2>
<ul>
  <li>Gerber files are ready for PCB manufacturing</li>
  <li>Simulation can be tested in Proteus</li>
</ul>

<hr>

<h2 align="center">👨‍💻 Author</h2>
<p align="center">
  <b>Your Name</b><br>
  Electrical & Electronics Engineer
</p>
