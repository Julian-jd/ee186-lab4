# ee186-lab4

Part 2 ADC
-  What are the different bit resolutions can you set the ADC? What is the maximum sampling
rate at each of these resolutions? Where did you find this information in the datasheet?
	- can set the ADC to use 12, 10, 8, 6 bit resolutions. 
	- Max sampling
		- 12: 5.33
		- 10: 6.15
		- 8: 7.27
		- 6: 8.88 
		- Note: these are for fast channels which is what we will use
	- found this information on the ADC characteristics page 214 on the STM32L4R datasheet
	
- Why do you need a voltage divider circuit? What would happen if the photodiode is directly
connected to the board?
	- basically we want to create a voltage from the change in brightness the photoresistor is detecting. 
	if we wired directly to the stm32 there wouldn't be something to produce a voltage baseed off the light. 
	so with a resistor divider we bias the formula to create a voltage at the midpoint which feeds into the ADC

-circuit diagrams: https://drive.google.com/file/d/1_hZyEe0F9fuI8awaNqMFCeH9Jh_yAG4N/view?usp=sharing
-photo resistor video : https://drive.google.com/file/d/1JgN5GtNfRJ55f4oMP89CQBCjhtJXn2qz/view?usp=sharing

Part 3 DAC:
- If B = 9, what is Vout? Express your answer in terms of Vref . Use the DAC mode that
provides the best resolution available on your MCU (refer to the data sheet).
	- Vout = (9/ 4096) * Vref
	- found that 12 bit is the best available DAC mentioned on datasheet
- incrementing and decrementing screenshot: https://drive.google.com/file/d/1azn1uKe5Co-l3Pjy52CItIrdv_zfWeit/view?usp=sharing
- How does the sampling rate of the DAC affect the quality of the output waveform? 
	- With a slow sampling rate we would notice to see a lot more distortion since the DAC output looks like a staircase,
	and if we're too low we void nyquist criterium if our sampling rate is below 2fs. With a higher sampling rate we would
	increase steps per cycle creating steps that are smaller which can be closer to match the curve.
- What are the differences in sound perception between sine, square, and sawtooth waves? 
	- sine doesn't have harmonics it's just a singular frequency sounds smooth
	- square: has only odd harmonis so it sounds like a buzz
	- sawtooth : contains both odd and even harmonics. sounds sharp
- Why do we need a capacitor in the signal path when sending an audio signal to a speaker or earphones?
	- we need a capacitor since we see a DC offset from the output swing. So we have a cpactiro to block the DC component
	and allow AC to flow into the speaker. This prevents overheating the speaker.
- picture of waveform from DAC: https://drive.google.com/file/d/1dF7ziD2pccxmknILe7ddfx3azwiTo2EY/view?usp=sharing
	
Part 4 Music: 
- video with nice sounding notes https://drive.google.com/file/d/1i6JPuNvfKI-l8Njaxh1yqu5acRVDV0Gs/view?usp=sharing

