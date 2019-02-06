>[HOME](https://github.com/AndreaDev3D/Trading-KillerBot)  | [CONDITION](#CONDITION) | [PROPERTY](#PROPERTY) | [LOGIC](#LOGIC) | [TYPE](#TYPE) | [SCREENSHOT](#SCREENSHOT)

# CONDITION
Condition | Meaning 
------------ | ------------- 
ChikouVsKumoPast | Se la Chikou e sopra la kumo = 1<br/>Se la Chikou e sotto la kumo = -1 
KumoFuture | Se SpanA é sopra SpanB = 1<br/>Se SpanA é sotto SpanB = -1
CANDleVsSpanA | Se la cANDela attraversa Span A dal basso verso l'alto = 1<br/>Se la cANDela attraversa Span A dall'alto verso il basso = -1
CANDleVsSpanB | Se la cANDela attraversa Span B dal basso verso l'alto = 1<br/>Se la cANDela attraversa Span B dall'alto verso il basso = -1
CANDlevsKumo | Se low é sopra la Kumo = 1<br/>Se high e sotto la Kumo = -1
CANDleVsTenkan | Se low é sopra la Tenkan = 1<br/>Se high e sotto la Tenkan = -1
CANDleVsKijun | Se low é sopra la Kijun = 1<br/>Se high e sotto la Kijun = -1
TenkanVsKumo | Se Tenkan é sopra la Kumo = 1<br/>Se Tenkan e sotto la Kumo = -1
KijunVsKumo | Se Kijun é sopra la Kumo = 1<br/>Se Kijun e sotto la Kumo = -1
TenkanKijunCross | Se Tenkan crossa verso l'alto la kijun = 1<br/>Se Tenkan crossa verso il basso la kijun = -1
TenkanKijunCrossWeak | Se TenkanKijunCross = 1 e Tenkan e kijun sono sotto Kumo = 1<br/>Se TenkanKijunCross = -1 e Tenkan e kijun sono sopra Kumo = -1
TenkanKijunCrossStrong | Se TenkanKijunCross = 1 e Tenkan e kijun sono sopra Kumo = 1<br/>Se TenkanKijunCross = -1 e Tenkan e kijun sono sotto Kumo = -1
TenkanCANDleCross | Se Tenkan attraversa una cANDela green = 1<br/>Se Tenkan attraversa una cANDela red = -1
KijunCANDleCross | Se Kijun attraversa una cANDela green = 1<br/>Se Kijun attraversa una cANDela red = -1

# LOGIC
* OpenType  :
	* AllSignals :
		* Se(ChikouVsKumoPast = 1  AND KumoFuture = 1  AND CANDleVsSpanA = 1  AND CANDleVsSpanB  = 1 AND CANDlevsKumo = 1 ) LongPosition() CANDleVsSpanA= 0 CANDleVsSpanB= 0 CANDlevsKumo= 0
		* Se(ChikouVsKumoPast = -1 AND KumoFuture = -1 AND CANDleVsSpanA = -1 AND CANDleVsSpanB  = -1 AND CANDlevsKumo = -1 ) ShortPosition() CANDleVsSpanA= 0 CANDleVsSpanB= 0 CANDlevsKumo= 0
	* StrongCross :
		* Se(ChikouVsKumoPast = 1  AND KumoFuture = 1  AND TenkanKijunCrossStrong = 1 )  LongPosition() TenkanKijunCrossStrong = 0
		* Se(ChikouVsKumoPast = -1 AND KumoFuture = -1 AND TenkanKijunCrossStrong = -1 ) ShortPosition() TenkanKijunCrossStrong= 0
	* WeakCross :
		* Se(TenkanKijunCrossWeak = 1, il minimo della cANDela al presente = maggiore di tenkan e kijun ) LongPosition() TenkanKijunCrossWeak = 0
		* Se(TenkanKijunCrossWeak = -1, il massimo della cANDela al presente = minore di tenkan e kijun ) ShortPosition() TenkanKijunCrossWeak = 0
	* BreakoutKumo :
		* Se(CANDleVsSpanA = 1, il valore di CANDleVsSpanB = 1, il valore di  CANDlevsKumo = 1 )  LongPosition() CANDleVsSpanA= 0 CANDleVsSpanB= 0 CANDlevsKumo = 0
		* Se(CANDleVsSpanA = -1, il valore di CANDleVsSpanB = -1, il valore di  CANDlevsKumo = -1 )  ShortPosition() CANDleVsSpanA= 0 CANDleVsSpanB= 0 CANDlevsKumo= 0
	* TwistKumoFutura :
		* Se(KumoFuture = 1 ) LongPosition() KumoFuture = 0
		* Se(KumoFuture = -1 ) ShortPosition() KumoFuture = 0

* CloseType AND isRoe
	* TenkanWeak :
		* LONG : Se(TenkanCANDleCross = 1) allora ClosePosition TenkanCANDleCross = 0
		* SHORT: Se(TenkanCANDleCross = -1 ) allora ClosePosition TenkanCANDleCross = 0
	* TenkanStrong :
		* LONG : Se(CANDleVsTenkan = 1 ) allora ClosePosition CANDleVsTenkan = 0
		* SHORT: Se(CANDleVsTenkan = -1 ) allora ClosePosition CANDleVsTenkan = 0
	* KijunWeak :
		* LONG : Se(KijunCANDleCross= 1 ) allora ClosePosition KijunCANDleCross= 0
		* SHORT: Se(KijunCANDleCross= -1 ) allora ClosePosition KijunCANDleCross= 0
	* KijunStrong :
		* LONG : Se(CANDleVsKijun = 1  ) allora ClosePosition CANDleVsKijun = 0
		* SHORT: Se(CANDleVsKijun = -1 ) allora ClosePosition CANDleVsKijun = 0
	* Kumo :
		* LONG : Se(CANDleVsSpanA = -1 OR CANDleVsSpanB = -1 ) allora ClosePosition
		* SHORT: Se(CANDleVsSpanA = 1 OR CANDleVsSpanB = 1 ) allora ClosePosition
	* ProfitClose :
		* LONG : ClosePosition
		* SHORT: ClosePosition
* StopLossType AND isNotRoe
	* TenkanWeak :
		* LONG : Se(TenkanCANDleCross = 1  ) allora ClosePosition TenkanCANDleCross = 0
		* SHORT: Se(CANDleVsTenkan = -1 ) allora	ClosePosition	CANDleVsTenkan = 0
	* TenkanStrong :
		* LONG : Se(CANDleVsTenkan = 1 ) allora ClosePosition	CANDleVsTenkan = 0
		* SHORT: Se(TenkanCANDleCross = -1  ) allora ClosePosition TenkanCANDleCross = 0
	* KijunWeak :
		* LONG : Se(KijunCANDleCross= 1 ) allora ClosePosition KijunCANDleCross= 0
		* SHORT: Se(KijunCANDleCross= -1 ) allora ClosePosition  KijunCANDleCross= 0
	* KijunStrong :
		* LONG : Se(CANDleVsKijun = 1 ) allora ClosePosition  CANDleVsKijun = 0
		* SHORT: Se(CANDleVsKijun = -1 ) allora ClosePosition  CANDleVsKijun = 0
	* KumoWeak :
		* LONG : Se(CANDleVsSpanA = -1 AND CANDleVsSpanB = -1 ) allora ClosePosition 
		* SHORT: Se(CANDleVsSpanA = 1 AND CANDleVsSpanB = 1 ) allora ClosePosition 
	* KumoStrong :
		* LONG : Se(CANDleVsSpanA = -1 AND CANDleVsSpanA = -1 AND CANDlevsKumo = -1 ) allora  ClosePosition
		* SHORT: Se(CANDleVsSpanA = 1  AND CANDleVsSpanB = 1  AND CANDlevsKumo = 1  ) allora ClosePosition
	* Stoploss :
		* LONG : ClosePosition
		* SHORT: ClosePosition
  	
# PROPERTY
Property | Meaning | Default
------------ | ------------- | -------------
OnlySignal | Send only signal AND NO POSITION will be opened | true
TradingLot | Amount di StANDard lot da investire | 0.01
MinProfitInPips | Amount min di pips per chiudere la posizione in positivo | 300
StopLossInPips | Amount min di pips per chiudere la posizione in negativo | 250
OpenType | ------------- | ------------- 
AllSignals | 1 | true
StrongCross | 2 | false
WeakCross | 3 | false
KumoBreakout | 4 | false
KumoTwistFutura | 5 | false
ClosingType | ------------- | ------------- 
TenkanWeak | 1 | true
TenkanStrong | 2 | false
KijunWeak | 3 | false
KijunStrong | 4 | false
Kumo | 5 | false
Profit| 6 | false
StopLossType | ------------- | ------------- 
TenkanWeak | 1 | true
TenkanStrong | 2 | false
KijunWeak | 3 | false
KijunStrong | 4 | false
KumoWeak | 5 | false
KumoStrong | 6 | false
Stoploss | 7 | false
Telegram Enable | Se `true` il bot invia aggiornamenti su posizioni e deal  | false
Telegram Token | Il Token del vostro telegram bot  | string
Telegram ChatID | Il vostro telegram chat ID | string

# TYPE
PositionType| Value
------------ | -------------
NoPosition | 1
LongPosiotion | 2
ShortPosition | 3

OpenType | Value | Color
------------ | ------------- | ------------- 
AllSignals | 1 | Red
StrongCross | 2 | Red
WeakCross | 3 | Red
KumoBreakout | 4 | Red
KumoTwistFutura | 5 | Red

CloseType | Value | Color
------------ | ------------- | ------------- 
TenkanWeak | 1 | Red
TenkanStrong | 2 | Red
KijunWeak | 3 | Red
KijunStrong | 4 | Red
Kumo | 5 | Red
Profit| 6 | Red

StopLossType | Value | Color
------------ | ------------- | ------------- 
TenkanWeak | 1 | Red
TenkanStrong | 2 | Red
KijunWeak | 3 | Red
KijunStrong | 4 | Red
KumoWeak | 5 | Red
KumoStrong | 6 | Red
Stoploss | 7 | Red

# SCREENSHOT
TenkanKijunCrossWeak Long
![TenkanKijunCrossWeak](https://image.prntscr.com/image/j4KR3Y2JSzqaVZr9U2CRTA.jpg)

TenkanKijunCrossWeak Short
![TenkanKijunCrossWeak](https://image.prntscr.com/image/pf3joOwjQ3qimTggW9GRmw.jpg)

TenkanKijunCrossStrong Short
![TenkanKijunCrossStrong](https://image.prntscr.com/image/XfOxfqasQkGgKoFAvgyFKA.jpg)

TenkanKijunCrossStrong Long
![TenkanKijunCrossStrong](https://image.prntscr.com/image/XFrVKNvwTYqw-DDJJiwbJA.jpg)

TenkanStrongClose Long
![TenkanStrongClose](https://image.prntscr.com/image/xq5g-BZoQpCU3TMALHUE-w.jpg)

TenkanStrongClose Short
![TenkanStrongClose](https://image.prntscr.com/image/77SdxxU1QtWmIhaCEQ1OWw.jpg)

TenkanWeakClose Long
![TenkanWeakClose](https://image.prntscr.com/image/zYz84N5DSyuzYs_mtoEw7Q.jpg)

TenkanWeakClose Short
![TenkanWeakClose](https://image.prntscr.com/image/k4lFYrOwT3a3AethKLWAqA.jpg)

# HOW TO INSTALL
WIP

# DOWNLOAD
>[Ichimoku KillerBot.ex5](https://github.com/AndreaDev3D/Trading-KillerBot/raw/master/MT5%20Bot/Ichimoku%20KillerBot.ex5)

##### disclaimere : This Bot library is intended to be used as is AND does not guarantee any particular outcome or profit of any kind. Use it at your own risk!