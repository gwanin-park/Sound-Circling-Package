Download Original
https://github.com/gwanin-park/Sound-Circling-Package/releases/tag/v1.0.0

Principles of Text-Based Audiovisual Representation
The principle of text-based audiovisual representation refers to a method in which data composed of text, numbers, and symbols is converted into sound and images that can be played back.
Conventional digital files store sound and visual information as audio data and image data, respectively. In contrast, text-based audiovisual representation converts this information into collections of characters and symbols, stores it in that form, and uses dedicated software to read the data and reproduce the original sound and images.
The term "text" in this context does not refer only to ordinary written language. It also includes numbers, symbols, and binary data composed of 0s and 1s, as well as other forms of information that computers can represent as text.
One example of a program based on this concept is Sound Circling.
Sound Circling is a program that converts sound and visual information through separate processing methods and handles the resulting data using structures called Sound Rings and Pixel Lines. The converted data can be saved in dedicated file formats and later imported, interpreted, and played back.
The principle of text-based audiovisual representation is divided into two main categories: Text Cluster Sound and Dot Cluster Display.
Text Cluster Sound
Text Cluster Sound is a method of converting sound information into multiple characters, numbers, and symbols, storing the resulting data, and reading it again to reproduce sound.
In Sound Circling, Text Cluster Sound is divided into two processing methods: MIDI and conventional audio.
1-1. MIDI Processing
Principle
MIDI is not a file containing an actual recording of sound. Instead, it stores musical information such as note numbers and performance instructions. Therefore, MIDI processing does not primarily handle recorded audio waveforms. It focuses on information such as note numbers, playback timing, and note duration.
Sound Circling reads the note numbers contained in a MIDI file and associates them with individual Sound Rings.
For example, lower-pitched notes can be represented by smaller rings, while higher-pitched notes can be represented by larger rings. Each ring is associated with data that identifies the corresponding note, allowing the program to retrieve the relevant information at the appropriate playback time.
In this structure, the Center Point serves as the central reference for playback timing and data progression. The Sound Line rotates around the Center Point, and the Scan Point, located at the end of the Sound Line, is used to read data associated with the rings.
Process
When a user imports a MIDI file, the program first reads the note numbers and performance information contained within the file.
It then separates the individual note events and converts information such as note numbers and playback timing into a format that Sound Circling can process.
The converted information is associated with individual Sound Rings. Each ring contains information related to its corresponding note number, allowing the program to determine which note should be produced.
The resulting data can be saved as a TXT file. This file contains converted MIDI information in a format that Sound Circling can read again.
When the saved TXT file is imported, the program checks its file format and internal data. It then reads the characters and numbers recorded in the file and reconstructs the note numbers and performance information.
Once playback preparation is complete, the program organizes the relevant ring data according to the timing of each note. When playback begins, the Sound Line rotates, and the Scan Point reads the rings associated with the corresponding note numbers.
The program uses the retrieved note numbers and performance information to generate and output sound. This process repeats according to the musical sequence, resulting in MIDI playback.
Analogy
This process is similar to the relationship between sheet music and a musician.
Sheet music records which notes should be played, when they should be played, and how long they should last. However, sheet music itself does not produce sound. A musician must read the notation and perform it using an instrument.
In MIDI processing, note numbers and performance information serve as the sheet music, while the Sound Circling program serves as the musician. The program reads the individual note instructions and converts them into audible sound.
1-2. Conventional Audio Processing
Principle
Unlike MIDI, conventional audio files contain actual recorded or generated sound. Examples include MP3 files, WAV files, and voice recordings.
Conventional audio contains waveform information that changes over time, such as human speech and musical instrument sounds. Sound Circling processes this waveform information by dividing it into numerical data and converting it into a format compatible with its ring system.
Two important techniques used in this process are sampling and quantization. Sampling measures changes in sound at regular time intervals, while quantization represents the measured values numerically.
The converted audio data can be represented using numerical formats such as PCM16. It can then be encoded into character-based data using an encoding method such as Base64 and recorded in a TXT file.
This does not mean that each individual character represents one sound. Instead, the complete encoded data contains waveform information that must be read and reconstructed by the program before sound can be produced.
Process
When a user imports an MP3 or WAV file, the program first analyzes the file and reads its internal audio data.
It then divides the sound waveform into regular time intervals and converts the measured values into numerical data.
The resulting audio data is reorganized according to the number of rings used by Sound Circling. Depending on the ring count, parameters such as bit depth, sampling frequency, and sample-holding intervals can vary.
For example, a larger number of rings can allow more detailed audio information to be represented, while a smaller number of rings results in a representation using relatively less information.
The converted data is organized into a numerical format such as PCM16 and encoded into characters for storage. It is then recorded in a TXT file. If the amount of data is large, it can be divided into multiple sections.
When the saved TXT file is imported again, the program first checks its format and internal structure.
It then reconstructs the numerical data from the character-based representation. Data encoded with Base64 is decoded into its original binary form, and compressed data is decompressed when necessary.
The reconstructed audio data is organized for playback. The program checks the relevant ring count and sampling information before connecting the data to the Sound Circling playback structure.
When playback begins, the program outputs the reconstructed waveform data in sequence. The Sound Line and Scan Point visually represent the progression of the data and changes in the audio.
Unlike MIDI processing, conventional audio processing does not primarily read note numbers. Instead, it handles numerical data corresponding to the actual audio waveform. The visual length of the Sound Line can also change according to sound amplitude.
Through this process, audio data stored in character form is reconstructed and played back as sound.
Analogy
This process is similar to dividing a recorded musical performance into multiple sections and storing them for later playback.
A recording contains changes in the actual sound produced during a performance. If the recording is divided into sections and those sections are read again in the correct order, the music can be reproduced.
In conventional audio processing, Sound Circling converts this audio information into a format compatible with its ring system, stores it, and later reads it to reconstruct the sound.
Radio Waveform Processing
Principle
The radio function in Sound Circling receives internet radio broadcasts and processes the incoming sound through its waveform-based ring system.
Speech and music from radio stations are delivered to the program through internet audio streams. The program receives this audio signal and applies a waveform-based processing method similar to conventional audio processing.
Therefore, radio processing does not read musical note numbers like MIDI. Instead, it processes the actual audio waveform.
Process
When a user opens the Radio tab and selects a station, the program attempts to connect using the station's streaming address.
Once the connection is established, audio data is received through the internet.
The program processes the incoming sound in segments and extracts data corresponding to its waveform.
The extracted data is converted into a format compatible with Sound Circling's waveform-based ring processing system. The audio is processed according to the selected ring count, and the program reads the resulting data to produce sound.
During playback, changes in sound amplitude and other audio characteristics can be represented visually through the movement of the rings and Scan Point.
This process continues as long as the broadcast stream is being received. As a result, radio broadcasts can be received in real time and played through the Sound Circling ring system.
Analogy
This is similar to a conventional radio receiver that receives a broadcast signal, passes it through an internal processing unit, and outputs the resulting sound through a speaker.
The difference is that Sound Circling processes the incoming broadcast audio through its waveform-based ring system.
Dot Cluster Display
Dot Cluster Display is a method of converting visual information into collections of dots and symbols to reconstruct images on a screen.
The term "dot" in this context does not refer to standard tactile Braille specifications. Instead, it describes the use of dot-shaped symbols to represent visual information.
Principle
A digital image consists of numerous pixels, each of which contains positional and color information.
Sound Circling converts this pixel color information into character-based symbols.
The RGB color model uses three color channels: Red (R), Green (G), and Blue (B). Each channel can be represented using 8 bits, meaning that a single pixel contains a total of 24 bits of color information.
Sound Circling converts this color information into binary values consisting of 0s and 1s, and then represents those values using the symbols ● and ○.
In this representation, ● corresponds to 0, while ○ corresponds to 1. Therefore, one pixel can be represented by a sequence of 24 dot symbols.
When multiple pixel data sequences are combined, they form a Pixel Line. Multiple Pixel Lines are then arranged to construct an entire image frame.
A video does not consist of a single image. Instead, multiple frames are displayed in chronological order to represent movement. Therefore, each frame also contains information identifying its sequence and playback time.
Process
When a user imports a video file, such as an MP4, the program first identifies its visual information and audio information.
It then separates the screen data from the sound data and processes them independently.
The program first processes the visual data.
It extracts frames from the video at specific time intervals. During the Sound Circling video conversion process, each frame is extracted and converted according to the selected pixel count.
For example, if the user selects 10,000 pixels, each frame is represented using 10,000 pixels of data.
The program then reads the RGB color information of each pixel. The red, green, and blue values are extracted numerically and converted into binary values consisting of 0s and 1s.
The converted binary data is then represented using the symbols ● and ○. These symbols are arranged according to the positions of their corresponding pixels. Multiple pixel sequences are combined to form Pixel Lines.
Each frame is then assigned a frame number and timestamp. If the amount of video data is large, it is divided into multiple TXT files for storage.
When the saved video ZIP file is imported again, the program checks its internal SCREEN folder and reads the TXT files contained within it.
It identifies the frame numbers and timestamps recorded in the files and organizes the data in the correct sequence.
The character data represented by ● and ○ is then read and converted back into binary values. These binary values are subsequently reconstructed into RGB color information.
The reconstructed color information is assigned to the corresponding pixel positions. The program processes the Pixel Line data in sequence and determines the RGB values to be displayed for each pixel.
The browser's display system then uses these RGB values to render the actual image on the screen.
This process is repeated for each frame. As the frames are displayed continuously, the screen changes over time, producing a complete video.
Analogy
This process is similar to a card stunt performed by a large group of people.
When many people stand in predetermined positions and hold cards of different colors, they collectively create an image.
Each person corresponds to a pixel, while the color of each card corresponds to the RGB color information of that pixel.
When people change their cards in a predetermined sequence, the displayed image changes as well. Similarly, a video is created by assigning color information to individual pixels and displaying successive frames in chronological order.
Audio Processing in Video
Principle
A video contains not only visual information but also audio information.
Sound Circling separates the visual and audio components of a video and processes them independently. The visual component is processed using the Dot Cluster Display method, while the audio component is processed using the waveform-based ring system used for conventional audio.
Therefore, the sound contained in a video is not stored as part of its pixel data. Instead, it is organized as a separate set of audio data.
Process
When a user imports a video file, the program first extracts the audio information contained within it.
The extracted sound is processed in the same way as conventional audio. Its waveform is analyzed, measured at regular time intervals, and converted into numerical data.
The data is then organized according to the ring count used by Sound Circling and converted into a format such as PCM16.
The converted audio data is encoded into character-based information and stored in the SOUND folder. If the amount of data is large, it is divided into multiple TXT files.
When the user imports the video ZIP file again, the program checks both the SCREEN and SOUND folders.
The data in SCREEN is reconstructed into RGB color information, while the data in SOUND is reconstructed into numerical audio information.
The timing information of both components is then checked so that they can be prepared for synchronized playback.
When playback begins, the visual component is displayed according to the frame sequence, while the audio component is output using the reconstructed audio data.
Through this method, the visual and audio components are stored separately but can still be played together as a single video.
Sound Circling Storage System
Sound Circling stores converted data in dedicated file formats.
MIDI and conventional audio can be saved as TXT files. MIDI TXT files contain note numbers and performance information, while conventional audio TXT files contain audio data, such as PCM16, encoded into character-based information.
Videos are saved as ZIP files. Inside the ZIP archive, the SCREEN folder contains visual data, while the SOUND folder contains audio data.
SCREEN contains frame numbers, timestamps, and symbol data representing RGB color information. SOUND contains audio data extracted from the video.
These saved files are different from the original source files. Therefore, even if the original MP3, MIDI, or MP4 file is no longer available, the saved TXT or ZIP file can still be used for playback.
However, these files require Sound Circling or another compatible player capable of understanding and interpreting their internal data structures.
Ring Count and Pixel Count
Sound Circling allows users to adjust both the ring count and the pixel count.
The ring count can be configured from a minimum of 1 to a maximum of 50,000. The ring count does not merely change the number of circles displayed on the screen. It also affects how waveform data is structured during conventional audio processing.
A larger ring count allows more audio information to be represented, while a smaller ring count results in a representation using relatively less information.
Therefore, the ring count is a parameter that controls the precision and complexity of audio data representation.
However, increasing the ring count of a file that was originally converted using a smaller ring count does not restore audio details that were already lost during conversion. To obtain a higher level of detail, the original source file must be imported and converted again.
The pixel count of a video can also be adjusted. A larger pixel count allows more color information to be represented in each frame, but it also increases the amount of data that must be processed and stored.
Conclusion: The Principle of Text-Based Audiovisual Representation
The principle of text-based audiovisual representation is a method of converting sound and visual information into data composed of characters, numbers, and symbols, which can later be read by dedicated software and reproduced as sound and images.
Text Cluster Sound is divided into MIDI and conventional audio processing. MIDI processing focuses on note numbers and performance information, while conventional audio processing focuses on actual sound waveform data.
Radio processing handles audio data received through internet broadcasts using the waveform-based ring system.
Dot Cluster Display converts pixel positions and RGB color information into dot-shaped symbols and reconstructs them into visual images.
Sound Circling combines these methods within a single program. It converts different types of data, stores them, and later imports, interprets, and reproduces them.
Ultimately, the central idea of text-based audiovisual representation is to use text not merely as a means of recording written language, but as a data representation method capable of storing, transmitting, and reproducing sound and visual information.
