# ECE Research project – Voice recognition
This a project by Angus Maclean completed as undergraduate research while on placement at Georgia Institute of Technology under the supervision of Dr James Hamblen. 
The project began by completing a tutorial task from ECE4180 to implement Alexa on a Raspberry Pi zero. This was completed by following the tutorial shown below and setting up an Amazon developer account. 
https://lifehacker.com/the-simplest-way-to-build-a-raspberry-pi-powered-amazon-1794218212
![](https://www.google.com/imgres?imgurl=https%3A%2F%2Fimages.pexels.com%2Fphotos%2F248797%2Fpexels-photo-248797.jpeg%3Fauto%3Dcompress%26cs%3Dtinysrgb%26h%3D350&imgrefurl=https%3A%2F%2Fwww.pexels.com%2Fsearch%2Fnature%2F&docid=ShwNVOdFBcmkxM&tbnid=0BGSuulMzOpmDM%3A&vet=10ahUKEwiI6_24xujaAhXqV98KHWnyB60QMwiuASgAMAA..i&w=875&h=350&bih=576&biw=1584&q=images&ved=0ahUKEwiI6_24xujaAhXqV98KHWnyB60QMwiuASgAMAA&iact=mrc&uact=8)

This was achieved however results were unreliable with a Scottish accent and it was felt this would produce problems down the road.  However, following this the USB microphone was configured and taking good recordings.

https://youtu.be/owqXLKxKJOk

After this the google gcloud service was trialled. This would not function on the Pi zero due to a definition in the libraries. However, this was implemented on a Windows PC to test repeatability. This was found to be preferable and the code was developed to use the google python libraries. This was first tested using the streaming mic as was done with Alexa. The streaming microphone example was provided by the Google cloud Speech to text API documentation. https://cloud.google.com/speech-to-text/docs/streaming-recognize#speech-streaming-mic-recognize-python

https://youtu.be/AAGVepDV2dY




The first stage was to record wav files and store them correctly in a user defined folder. This was done with the assistance of some code found while researching. This was adapted and addressing put in to create registration.py and 2 gen wav.py. 

Once wav files were being generated repeatably a fft program was written to analyse them based on https://stackoverflow.com/questions/23377665/python-scipy-fft-wav-files. Once the fft was carried out the peaks needed to be identified. This was done by utilising the peakutils library. The program then sorts peaks by magnitude and identifies them by the frequency they occur at. The program then compares the top 10 highest amplitude peaks against another top dataset 10 highest amplitude peaks. If the number that match is above the acceptance criteria the system toggles open/closed and if the sample fails, then the system maintains its current state. This allowed test2.py to be built.

Further study of the google api opened the avenue to use it both for word identification as well as user identification. The spoken password is passed to the api as the same trimmed wav file as is used in the comparison. If the api can distinguish the password the analysis is started. Using test2.py variables that effected the type 1 and type 2 error rate were identified. Before optimisation the false positive rate was as high as 100% and a true negative rate as high as 37%. The high type I error was due to the minimum distance between peak being very small. This led to crowding of points on one frequency. This in turn made it easy to miss many peaks. The type II was caused by poor resolution of lower amplitude frequency components. This was prevalent in words like open and arm where a vowel sounds are dominant. This was amended by changing the parameters of the findpeaks() function. Including these 2 parameters 7 variables were optimised to allow the system to function at what is considered acceptable parameters. Words easily distinguished by the API yielded type I errors as low as 0% and averaging 23% and type II error as low as 0% and averaging 5%.
 
Parameter	  Before Optimisation	 After Optimisation
Recording Threshold	1400	             1000
Frequency drift	         30	             82.5
Acceptance	         0.8	              0.7
Buffer of silence	  0	              0.1
Max #peaks	         10	             10
Min Peak Threshold	 0.3	             0.01
Min Peak Distance	 30	             220

It was found that by looking at the local maximum for each octave the most prevalent peaks were shown. 220hz was chosen as this is the distance from middle C to C5. The primary peak in male speech is much lower than this, 85 – 180hz, however, the small prevalent component peaks tend to reach as high as 8000hz so breaking the sample up this way was acceptable. This is demonstrated in the figure below of the frequency domain and time domain figures of the phrase “It’s Me”.
 
Due to this change in peak spacing, the parameter for frequency drift had to be changed. This was set to 3 notes spacing, however, this is a very lax value and could be tightened. This however, leaves room for tonal changes due to sour throats and colds. The acceptance variable was lowered as well due to the loss of doubling on peaks and the similar amplitudes of some of the smaller value peaks.   The buffer value adds silence to the wav file at the start and end. This allows the api to better decipher what is being said and reduces the clipping effect from the trim function.

Implementing on the Pi requires that several libraries be installed. These are numpy, scipy, PeakUtils, PyAudio and google-cloud-speech. These are installed using the command 

**sudo apt-get install -–upgrade <package>**

The microphone also needs to be targeted this is done by typing the following into the console:

**arecord -l**

this will tell you the card and device numbers assigned to each recording device. You now need to record this to a default sound file this is done by inputting:

**sudo nano .asoundrc**

Once the nano command is opened the file needs to be filled in with the data obtained using arecord -l. The template for this is as follows:

**pcm.!default {**
  **type asym**
  **capture.pcm "mic"**
  **playback.pcm "speaker"**
**}**
**pcm.mic {**
  **type plug**
  **slave {**
    **pcm "hw:<card number>,<device number>"**
  **}**
**}**
**pcm.speaker {**
  **type HW**
  **Card 0**
**}**

Save the file with Ctrl + O and close it with Ctrl + X. You can adjust the volume and record samples to test the microphone. To adjust the volume use:

**alsamixer**

And to test simply:

**arecord out.wav**
**aplay out.wav**

This uses the default of 8kHz sample frequency so will probably sound crackly this can be changed using the --rate=<frequency> parameter. 
A google cloud account must be created at https://cloud.google.com/speech-to-text/docs/quickstart-client-libraries. Once you create a service account you can download a JSON private key. Before the program can run the following line must execute. This could be done using an init.exe file:

**Export GOOGLE_APPLICATION_CREDENTIALS:<Path to gcloud JSON authentication file>**

Once this is complete all files can be run on the PI. For authenticating a windows or other device you only need to set up a new environment variable called GOOGLE_APPLICATION_CREDENTIALS with the path to the JSON file as its value using the command prompt:

**set GOOGLE_APPLICATION_CREDENTIALS=[PATH]**

The working computer demo is shown here:

https://youtu.be/4eKGUvOeOk8

In conclusion speech processing is still a developing field, however, with the availability of Amazon and Google API libraries, can be implemented well on hobbyist systems. The equipment need not be expensive, the microphone used with the pi is a simple $5 USB microphone and produce similar error rates to another $20 microphone.

Further work could be done in integrating outputs. The current program can be utilised in many ways but was primarily designed for home security. This would require using the RPi.GPIO library and the commands outlined in the supporting documentation. https://sourceforge.net/p/raspberry-gpio-python/wiki/BasicUsage/ The keyboard interrupt could also be changed for a word prompt, however, this would increase API calls in a noisy environment.  This could be implemented by carefully adjusting the threshold for recording the system. This would allow the system to be completely hands-free. More webwork could also be carried out to allow the use of a remote microphone, however, this would compromise the home security aspect.  

