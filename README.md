Ex No: 02 - Design & Implementation of Full Custom 2:1 MUX using Cadence EDA Tools

Aim

The aim is to design and simulate a full custom 2:1 multiplexer (MUX) using Cadence EDA tools, ensuring accurate logic operation through waveform analysis and verification.

Tools Required

Cadence EDA Suite

Virtuoso Schematic Editor (for circuit design)

Spectre Simulator (for circuit simulation)

Process Design Kit (PDK)

CMOS technology library (e.g., 180nm, 45nm node)

Computer System

Minimum 4GB RAM and a multi-core processor

Procedure

1. Launch Cadence Virtuoso Environment

Open the Cadence Virtuoso tool and set up the working library.

Create a new schematic cell view for the 2:1 MUX design.

2. Schematic Design

Select NMOS and PMOS transistors from the library.

Implement the following logic equation for the 2:1 MUX output:

Y = (A · S′) + (B · S)

Connect the respective transistors to form the desired logic.

Assign input voltage sources for control signal (S) and data inputs (A and B).

3. Simulation

Verify the schematic design for connection errors.

Launch the Analog Design Environment (ADE).

Configure transient analysis to observe switching behavior.

Set simulation parameters such as voltage levels, sweep range, and step size.

Use Spectre simulator to perform the analysis.

4. Waveform Analysis

Observe the output waveform to ensure correct MUX functionality.

Confirm that the output reflects the selected input (A or B) based on the control signal (S).

Circuit Diagram

1. 2:1 MUX USING CMOS

   <img width="850" height="569" alt="image" src="https://github.com/user-attachments/assets/d52be659-f174-4db8-a655-7d8c3f47c7a7" />

2.Schematic of Full Custom 2:1 MUX


  ![WhatsApp Image 2025-09-25 at 7 52 18 AM](https://github.com/user-attachments/assets/e56f305d-04d2-45ce-90b6-a6e16521183b)

 
3. Transient Response Setup
 
   ![WhatsApp Image 2025-09-25 at 7 52 17 AM](https://github.com/user-attachments/assets/ec347a7c-b5c3-45da-997b-d2a7a10581f6)

Output

1. Transient Analysis Output

   ![WhatsApp Image 2025-09-25 at 7 52 16 AM](https://github.com/user-attachments/assets/329bbe52-dbd1-4c4d-b091-e59362fb4822)

Results

Successfully designed the full custom 2:1 MUX schematic using Cadence EDA tools.

The simulation results verified the correct MUX functionality, where the output accurately followed the selected input based on the control signal.

The waveform analysis demonstrated proper switching behavior for different control signal states.





   
