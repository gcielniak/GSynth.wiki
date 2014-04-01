## Synth Commands
Global
* SynthReset (w)
* ClockDivider (w/r)
* MaxChips (r)
* MaxChipAddress (r)
* Name (r)
* UserMemory (r/w)

Chip
* Reset (w)
* Write (w)
* Read (r)

Voice
* Note (w)
* Volume (w)

Layer
* Volume
* Fine Tuning
* Coarse Tuning

Channel
* NoteOn/Off (w)
* Volume
* Expression
* Fine Tuning
* Coarse Tuning
* Pitchwheel
* Pitchwheel Range
* Program Change
* Poly

## Synth Features
- note on/off
- RPN/NRPN
- SYSEX
- running status
- AllNotesOff, AllSoundOff, ResetControllers, Reset
- direct and dynamic mapping
- poly and mono mode
- channel controllers
 - volume
 - expression
 - pitchwheel
 - pitchwheel range
 - fine tuning
 - coarse tuning
 - program change
 - poly (mono/x voices)
- layer controllers
 - volume
 - fine tuning
 - coarse tuning
 - synth specific
- AY specific controllers
 - tone
 - noise frequency
 - envelope shape
 - envelope frequency

## TODO
- banks (standard/user/chip specific) (partially implemented)
- patch management (partially implemented)

Synth Controllers (AY)
Name	Value	Range	Description
Channel Volume	CC:007 (0x07)	0-127	
Channel Expression	CC:011 (0x0B)	0-127	
Pitch Wheel	PW	0-16383	0x2000: centre
Program Change	PC	0-127	
Channel Fine Tuning	RPN: 0x01	0-16383	-100:100 cents
Channel Coarse Tuning	RPN: 0x02	0-127	-64:63 semitones
Store Patch	NRPN: 0x00	[0-1]	
Clear Patch	NRPN: 0x01	[0-1]	
Clear Bank	NRPN: 0x02	[0-1]	
Set Layer	NRPN: 0x03	[0-3]	
Direct Mapping	NRPN: 0x04	[0-1]	
Instrument Poly	NRPN: 0x10	0-16383: [0-1]	*
Pitch Wheel Range	NRPN: 0x11
RPN : 0x00	0-16383	* semitones + cents
Layer Volume	NRPN: 0x20	0-16383: [0-127]	*
Layer Fine Tuning	NRPN: 0x21	0-16383	* -100:100 cents
Layer Coarse Tuning	NRPN: 0x22	0-16383: [0-127]	* -64:63 semitones
Layer ADSR Attack	NRPN: 0x23	0-16383 [0-255]	
Layer ADSR Release	NRPN: 0x24	0-16383 [0-255]	
Layer Tone Duration	NRPN: 0x25	0-16383: [0-127]	
AY Tone Mode	NRPN: 0x30	[0-3]	*
AY Noise Frequency	NRPN: 0x31	[0-31]	*
AY Envelope Shape	NRPN: 0x32	[0-8]	*
AY Envelope Frequency	NRPN: 0x33	[0-65535]	14MSb
AY Envelope Frequency Fine	NRPN: 0x34	[2 LSbits]	2LSb
POKEY Osc Mode	NRPN: 0x40	[0-28]	
POKEY Distortion Type	NRPN: 0x41	[0-7]	
POKEY Filter Value	NRPN: 0x42	[0-65535]	14MSb
POKEY Filter Value Fine	NRPN: 0x43	[2 LSbits]	2LSb
POKEY Sync	NRPN: 0x44	[0-1]	
SID Tone	NRPN: 0x50	[0-15]	
SID Pulse Width	NRPN: 0x51	[0-4095]	
SID Volume Attack	NRPN: 0x52	[0-15]	
SID Volume Decay	NRPN: 0x53	[0-15]	
SID Volume Sustain	NRPN: 0x54	[0-15]	
SID Volume Release	NRPN: 0x55	[0-15]	
SID Sync/Mod Parameter	NRPN: 0x56	[0-65535]	
SID Sync/Mod Parameter Fine	NRPN: 0x57	[2 LSbits]	
SID Main Volume	NRPN: 0x58	[0-15]	
SID Filter Mode	NRPN: 0x59	[0-7]	
SID Filter Cut-off	NRPN: 0x5A	[0-7]	
SID Filter Resonance	NRPN: 0x5B	[0-15]	


### Sysex Protocol

F0 7D AA BB CC DD F7

AA: command [xyyyyyy]

x: 1 - send back the response (all read commands should have this bit set)

yyyyyy:
* 0x00 - synth reset, length = 4
* 0x01 - get synth name, length = 4 (response: variable length)
* 0x02 - get clock divider, length = 4 (response: length 5, [BB = value 7b])
* 0x03 - set clock divider [BB = value 7b], length = 5
* 0x04 - chip reset [BB chip 3b], length = 5
* 0x05 - chip read [BB CC = chip 3b, address 10b], length = 6 (response: length 7, [BB CC DD = chip 3b, address 10b, data 8b])
* 0x06 - chip write [BB CC DD = chip 3b, address 10b, data 8b], length = 7
* 0x07 - get max chips, length = 4 (response: length 5, [BB = value 7b])
* 0x08 - get max chip address, length = 4 (response: 6 [BB CC = value 14b])
* 0x09 - user memory read [BB CC - address 13b], length = 6 (response: length 7 [BB CC DD = address 13b, data 8b])
* 0x0A - user memory write [BB CC DD = address 13b, data 8b], length = 7
* 0x0B - get max user address, length = 4 (response: length 7 [BB CC DD - address 21b])

Instruments

Generic

Properties marked with * require timers

Instrument
poly
pitchwheel range
layer

volume
coarse pitch
fine pitch
duration*
adsr attack*
adsr release*
YM2612
LFO frequency
layer

feedback
algorithm
stereo
AM Sensitivity
FM Sensitivity
operator

total level
attack rate
decay rate
decay level
decay rate 2
release rate
rate scaling
amplitude modulation enable
multiple
detune
POKEY
AY
SID
TIA

AA: command [abbcccc]
a:
1 - send back response
bb:
00 - generic command
01 - generic write to cccc chip [BB CC - combined address [6b] and data [8b]], length = 6
10 - generic read from cccc chip [BB - address], length = 5
11 - chip cccc reset, length = 4
cccc: (if bb=00)
0x00 - synth reset, length = 4
0x01 - get synth name (a=1), length = 4
0x02 - get clock divider (a=1), length = 4
0x03 - set clock divider [BB = value], length = 5
0x04 - write to user memory [BB CC DD - combined address [13b] and data [8b]], length = 7
0x05 - read from user memory [BB CC - address], length = 6 (response 7)
0x06 - get number of chips (a=1), length = 4
0x07 - get max user address, length = 4 (response)
0x08 - long write [BB CC DD - chip 3b, address 10b, data 8b], length = 7
0x09 - long read [BB CC - chip 3b, address 10b, data 8b], length = 6 (response 7)
0x07 - get max user address, length = 4 (response: 5)
0x0D - SID specific command [see below]
0x0E - POKEY specific command [see below]
0x0F - AY specific command [see below]

BB: chip specific command [aaabbbb] (if cccc >= 0x0D)
aaa:
000 - chip specific command
001 - chip specific write to bbbb chip [CC DD - combined address [6b] and data [8b]], length = 7
010 - chip specific read from bbbb chip [CC - address], length = 6
011 - chip bbbb reset, length = 5

0x00 - set CC voice note to DD EE, length = 8
0x01 - set CC voice volume to DD, length = 7

AY section
bbbbb: (if aa=0)
0x00 - set CC voice tone to DD [2b], length = 7
0x01 - set CC voice noise frequency to DD [5b], length = 7
0x02 - set CC voice volume envelope shape to DD [5b], length = 7
0x03 - set CC voice volume envelope sync to DD [1b], length = 7
0x04 - set CC voice volume envelope frequency to DD EE FF [16b] , length = 9