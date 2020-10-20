# Generating g-code

- [ ] Run a simulation to confirm tool paths
- [ ] Check if your program runs in metric or imperial
- [ ] Note if your program Z-axis zero is from the top or bottom of the material

# Setup

- [ ] Machine is clear on all sides
- [ ] Home machine
- [ ] Double check the material dimensions
- [ ] Ensure material is securely fixed to the bed
- [ ] Zero x- and y-axis
- [ ] Confirm if z-axis zero is from the top or bottom of the material
- [ ] Zero z-axis to be *significantly above* the material
- [ ] Lower the max speed limits to be *very slow*
- [ ] Run the program at a very low speed, holding the e-stop ready
- [ ] Jog the head to be near zero
- [ ] Return to zero (`g0x0y0z0`)
- [ ] Lower the z-axis and find distance from material with feeler gauge
- [ ] Zero the z-axis using the *IMPERIAL* (inches) measurement from the feeler gauge (not mm)
- [ ] Start the spindle
- [ ] Confirm that your z-axis zero was set using *inches*
- [ ] Confirm that you zeroed the z-axis to the top/bottom of the material, matching your program
- [ ] Run the program

# Tear-Down

- [ ] Turn off spindle
- [ ] Remove your bit 
- [ ] Clear all remaining material from the bed
- [ ] Jog the machine to the back corner
- [ ] Power off the computer
- [ ] Turn off the controller box
- [ ] Wind the cable on the back of the computer
- [ ] Roll the cart back for storage
