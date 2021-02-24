Walk through for installation on Raspberry Pi to create an "insert" turnkey processor:

### Install required packages
```sh
sudo apt install cmake
sudo apt install ecasound
```

### Build the plugin 
```sh
wget https://github.com/werman/noise-suppression-for-voice/archive/master.zip
unzip master.zip 
cd noise-suppression-for-voice-master/
cmake -Bbuild-rpi -H. -DCMAKE_BUILD_TYPE=Release
cd build-rpi/
make
```

### Install the plugin
```sh
sudo cp bin/ladspa/librnnoise_ladspa.so /usr/local/lib/ladspa
export LADSPA_PATH=$LADSPA_PATH:/usr/local/lib/ladspa:/usr/lib/ladspa
echo "ladspa-register" | ecasound -c
```

### Get alsa working

At this stage you will need to [get ALSA working](https://wiki.archlinux.org/index.php/Advanced_Linux_Sound_Architecture) for whatever audio device you want to use. I used a generic USB audio adapter with stereo headphone and microphone input and output. I turned the mic gain down to minimum (zero dB) and the headphone up to maximum (zero dB) to approximate a line in and out. I set the USB device to be the default input and output for ALSA.

### To process sound from input to output:
```sh
ecasound -i alsa -o alsa -el:noise_suppressor_stereo,10
```

The final figure is the threshold for gating the audio, as a percentage. I used a low number to avoid the signal cutting in and out.

You can also use the [advanced options for ecasound](https://ecasound.seul.org/ecasound/Documentation/examples.html) to choose your input and output device, change sample frequencies and use various routing options.


## Additional options

### Startup

I put the `export` and `ecasound` commands into a shell script and had these [launch from rc.local](https://www.dexterindustries.com/howto/run-a-program-on-your-raspberry-pi-at-startup/)

### Hardware watchdog

I followed [these instructions](https://diode.io/raspberry%20pi/running-forever-with-the-raspberry-pi-hardware-watchdog-20202/) to setup the Raspberry Pi hardware watchdog to reset the device in case of a lockup.

### UPS Hat

I used one of the [UPS hats](https://uk.pi-supply.com/products/pijuice-standard) available so that in the event of power loss the Pi will automatically shut down. This, together with a startup script, turns it into a true turnkey audio processor.

### Running headless

This stumped me for a while - if you boot the Pi headless, the audio devices may change their order as the HDMI audio will no longer be detected.