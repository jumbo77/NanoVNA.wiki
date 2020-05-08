Welcome to the NanoVNA wiki!

Cal VNA need CAL-RESET First then goto CALIBRATE to CALIBRATE
Caution:
TX and RX port Max power is 0dbm(1mw）
Very SIMPLE Menu for new USER

Test SWR:
STIMULUS->Start Freq,STOP Freq
DISPLAY-FORMAT-SWR

Test S11:
DISPALY-FORMAT-LOGMAG
DISPALY-CHANNEL-CH0

Test S21:
DISPALY-FORMAT-LOGMAG
DISPALY-CHANNEL-CH1

SIGNAL Source:
STIMULUS->CW FREQ INPUT FREQ (50K-2.7Ghz for fw >=0.7.0)
you can hear freq on walkie talkie now.installed tcxo 26m so freq is stable.

Measure Ind:
Port 0 connect Indu 
DISPALY-FORMAT-SMITH
you can see measure xx nH mH uH

Measure Ind:
Port 0 connect Cap
DISPALY-FORMAT-SMITH
you can see measure xx nF uF pF
