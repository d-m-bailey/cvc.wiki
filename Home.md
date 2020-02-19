Welcome to the CVC wiki!

CVC (Circuit Validity Checker) is a program that checks a netlist for problems in circuit design.

<details>
 <summary> Input/Output Overview </summary>

Input:  
+ CDL Netlist (CDL:circuit definition language) is a SPICE-like format used to represent the schematic during LVS (layout-vs-schematic) using [Mentor Graphics Calibre](https://www.mentor.com/products/ic_nanometer_design/verification-signoff/circuit-verification/calibre-nmlvs/ "Mentor Calibre nmLVS") EDA tool  
+ Signal and device settings

Output: 
 <details>
  <summary> 
    List of possible errors
  </summary>

    * Logic shorts
    * Possible leaks
    * Hi-Z inputs
    * Forward biased diodes
    * Mosfet gate vs source
    * Mosfet source vs drain
    * Electrical over-stress
    * LDD devices with incorrect source
    * Expected value check
 </details>

</details>

<details>
 <summary> Installation & Requirements </summary>

Requirements
* gcc 4.9.3+
* Python 2.7.14+
* Kivy 1.10+
</details>