# Hearing Loss Simulation 
This is a local web app developed by a IDEAS Clinic co-op that simulates what noisy speech sounds like with age-related (presbycusis) hearing loss, then demonstrates how a noise suppression and high-frequency compensation filter can improve intelligibility.  

The demo takes a `.wav`clip of speech (ideally with some background noise) and runs it through an FIR (Finite Impulse Response) filter shaped like a presbycusis audiogram. It gives a flat response at low frequencies, sloping down to heavy attenuation (-25 to -60 dB) above) ~4 kHz, mimicking the classic age-related "ski slope" high-frequency loss. You can then run noise reduction and apply an inverse-shaped FIR filter that boosts the same high frequencies back (capped at +20 dB) to partially compensate - similar to how a hearing aid applies frequency-specific gain. The results can be played back in the browser to A/B compare. 

**This is an approximation, not a clinical simulation**. Real presbycusis involves more than a static frequency-gain curve (loudness recruitment, temporal processing changes, etc.) and the "enhancement" filter is a simplified stand-in for what a real hearing aid's DSP does. It is good for illustrating the concept, not for audiology training or claims about real hearing-aid performance. 

## How to Setup in Windows 
1. Download the [Hearing Demo](https://github.com/IdeasClinicUWaterloo/W27_HealthTech_Innovation_Challenge_Guides/releases/download/v1.0.0/hearing-demo.zip) zipped file and extract its contents.
2. In the extracted file, navigate to `hearing-demo` and click on the `setup.bat` file (Windows Batch File). This will create a virtual environment in `venv/` and installs everything from `requirements.txt` into it. 
3. A powershell window will pop up and the required libraries and packages downloading. Once it has finished you can do `Ctrl + click` on `http://127.0.0.1:5000` to get to the site.
4. To stop the server you can press `Ctrl + C`. 

## How to Setup in macOS
1. Download the [Hearing Demo](https://github.com/IdeasClinicUWaterloo/W27_HealthTech_Innovation_Challenge_Guides/releases/download/v1.0.0/hearing-demo.zip) zipped files and extract its contents.
2. In the extracted file, navigate to `hearing-demo` and click on the `setup.sh` file (Shell Script File). This will create a virtual environment in `venv/` and installs everything from `requirements.txt` into it.
3. To run it, go into Terminal and run the following commands:
   ```
   cd hearing-demo
   source venv/bin/activate
   python3 app.py
   ```
4. Then look for `http://127.0.0.1.5000` and press `Ctrl + click` to navigate to the demo.
5. To stop the server you can press `Ctrl + C`.

## Using the app 
1. Choose an audio file - the sample clip is preselected, or uploaded your own `.wav` (mono or stereo, any sample rate).
2. Simulate hearing loss - toggle on and pick mild/moderate/severe to hear the clip the way someone with that degree of presbycusis (age related hearing loss) would hear it.
3. Enable enhancement filter - toggle on to run noise reduction and compensation boost on top of whatever else is selected.
4. Click "Play with these settings". Playback happens through the browser, so it comes out of whatever output device (eg. headphones) your computer is currently set to use.
5. Click "Play original (no processing)" any time to A/B compare against the untouched source.
6. Suggested simulation flow: play original audio -> simulate severe loss with enhancement off -> same severe setting with enhancement on, to demo the before/after improvement.

## Choosing the Frequency Levels and Understanding Other Settings 
To provide a more realistic simulation with the frequency levels, reference this [chart](https://pmc.ncbi.nlm.nih.gov/articles/PMC4111352/table/table1-1084713810379609/) to get frequency values to represent using the sliders. The last value in the table is 6,000 so you can use that value for the 8 kHz frequency in the audiogram. The paper from where the chart above is found can be found [here](https://pmc.ncbi.nlm.nih.gov/articles/PMC4111352/). 

The vertical bar in the audiogram is what you can use to pull down to adjust values using your mouse however it does not reflect the value on the y-axis, the number above (eg. -10 dB) and the points connected with the line represent the y-axis hearing loss (dB) value. 

Below are the remaining inputs/settings: 
- **Simulate hearing loss (apply the audiogram above)** - check to hear the audio with simulated hearing loss 
- **Enable enhancement filter (noise reduction)** - gets rid of background noise and/or quieter constant noises 
- **Enable Nonlinear Frequency Compression (NFC)** - mimics hearing aid but relocating sound in a frequency band that is not audible with that level of hearing loss into an narrower band that is audible
- **Cut off frequency** - you can set this by looking at the graph where the steepest slope is (steepest decline) and estimating halfway between those frequencies to find the cutoff frequency
- **Top of affected band** - connected to the cutoff frequency and adjusts accordingly 
- **Amount** - changes the compression rate. It should be kept between the values of 1-4 and the smaller it is the bigger range of frequency someone can hear and the larger it is the more compressed the sound gets and starts to sound the same. Thus, it not great for severe hearing loss. This is because of the formula where frequency_out = frequency_cutoff + ((frequency_in - frequency_cutoff)/compression_rate). Meaning the greater compression_rate is the less is added to the frequency_cutoff so different values of frequency_in do not produce very different frequency_out values so everything starts to sound the same. 
