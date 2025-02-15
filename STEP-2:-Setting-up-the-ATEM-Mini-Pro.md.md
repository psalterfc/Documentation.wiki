## 1. **Displaying Images on the TV Screens**

     - On the ATEM Mini Pro, press the ON AIR or STREAM button.

     - The video signal will be transmitted to the ATEM Streaming Bridge.

     -  The bridge will convert and output the signal via SDI to the connected TV screens.

## 2. Turn on the church logo on the screen

     -  A CCC Kings House Logo has been configured on the ATEM Mini Pro to appear in the top-left corner of the screen when activated.
      
      Turn On the Logo

      - Press the ON AIR button under the DSK 1 section.
      
      - Your logo will now overlay onto the live video feed.




***


### Troubleshooting


**If no picture is appearing on the TV screens;**

    1. Check that the correct HDMI output is selected on the TV

    2. No Signal on TV: Check SDI cable connections and ensure the correct input is selected on the TV.

    3. No Streaming Output: Verify the ATEM Mini Pro and Streaming Bridge are on the same network.

    4. Lag or Delay: Adjust streaming quality settings based on network bandwidth.

This setup allows seamless video transmission from the ATEM Mini Pro to TV screens using the ATEM Streaming Bridge. 


**If your logo (bug) is not appearing on the ATEM Mini Pro output, follow these troubleshooting steps:**

    1. Verify the Logo is Loaded into the Media Pool
        * Open ATEM Software Control on your computer.

        * Navigate to the Media Pool tab.

        * Ensure the logo is correctly loaded in Media Player 1 or 2 (PNG format with transparency preferred).


    2. Check Downstream Key (DSK) Settings

        * Go to the Switcher tab in ATEM Software Control.

        * Under Downstream Key (DSK 1), ensure:

        * Fill Source is set to Media Player 1 (or where the logo is stored).

        * Key Source is set to Media Player 1 Key.

        * Clip & Gain settings are adjusted correctly (try default values first).

        * Pre-Multiplied Key is enabled (for transparent logos).


    3. Ensure DSK is Active

        * On the ATEM Mini Pro, press the DSK 1 button to activate it.

        * Press the ON AIR button to ensure the key is applied.

        * If the ON AIR button is not lit, press it to turn it on.


    4. Check the Keying Mode

        * If the logo still doesn't appear, test different keying modes:

        * Luma Key for black-and-white logos.

        * Chroma Key if using a solid background color.

        * Pre-Multiplied Key for transparent PNGs.


    5. Verify Output Settings

        * Ensure you are monitoring the Program Output (not just Preview).

        * Try switching HDMI/SDI outputs to another monitor to rule out display issues.

        * If streaming, check if the logo appears in the recorded/streamed feed.


    6. Restart and Reset

        * Restart both the ATEM Mini Pro and ATEM Software Control.

        * Reload the logo in the Media Pool.

        * If needed, reset the ATEM Mini Pro to default settings and reconfigure.



**_Still Not Working?_**

        * Try loading a different test image to confirm if it’s a logo issue.
       
        * Update ATEM Firmware using the latest version from Blackmagic Design.


## Next Steps  
- [Setting up the Lenovo Laptop (OBS and Zoom)](./Setting-up-the-Lenovo-and-HP-Laptop.md)  
- [Setting up the HP Laptop (Easy Worship)](./Setting-up-the-Lenovo-and-HP-Laptop.md)  