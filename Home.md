This is Teensy DCF77, a software to add ultraprecise time data to your Teensy by receiving and decoding long wave time signals from DCF77, located at Frankfurt/Main, Germany. This is possible with your Teensy and very few external hardware parts.

# Hardware Setup
You need a Teensy 3.x and the Teensy audio board.
Very little external hardware is needed:

![](https://github.com/DD4WH/Teensy-DCF77/blob/master/Teensy_time_signal_external_hardware.JPG)

The inductor and cpacitor form a resonator that resonates at the frequency of your desired time signal longwave station. Add a ground connection and some metres of simple wire as an antenna, and you´re done!

Use the formula given in the figure or one of the many calculation tools on the WWW for resonators to calculate which capacitor you need for the given inductance or your inductor.

http://wetec.vrok.de/rechner/cskreis.htm

A few hints on how to maximize the success with your setup:
*     connect GND of the MIC input to a ground connection (the heating for example): NEVER EVER USE THE GND CONNECTION OF YOUR MAINS CONNECTOR! (Do not even think about that!)
*     always use the coupling capacitor (100nF) to prevent MIC bias short circuit!
*     avoid/eliminate local noise:      



 --> this option could possibly not work, if you are too far away from Frankfurt or have too much local noise from all your plasma TVs, switching power supplies etc.


    buy a DCF77 receive module and connect the output to the Teensy LINEIN --> this should be a bullet-proof solution, if you are inside the 2000km circle around Frankfurt

SOFTWARE:

*     the Teensy audio board takes the MIC input signal and digitizes it with 176400ksps (so you are able to receive up to 88kHz)
*     that is a Direct Sampling Receiver like the really expensive and professional SDRs
*     the signal is bandpass-filtered around 77.5kHz
*     the signal is fed to a 256-point FFT for visual inspection AND for peak analysis in order to extract the time information bits
*     the signal is multiplied with a local oscillator working at 76900Hz
*     the signal is lowpass-filtered (however, the biquads are not very good at low frequencies, be careful here!)
*     you can hear the audio signal from DCF77 with a 600Hz tone (77500Hz-76900Hz) that´s the principle of a DC (direct conversion) receiver
