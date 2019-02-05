>[HOME](https://github.com/AndreaDev3D/Trading-KillerBot)  | [CONDITION](#CONDITION) | [PROPERTY](#PROPERTY) | [LOGIC](#LOGIC) | [TYPE](#TYPE) | [SCREENSHOT](#SCREENSHOT)

# CONDITION
Condition | Meaning 
------------ | ------------- 
ChikouVsKumoPast | Se la Chikou e sopra la kumo = 1<br/>Se la Chikou e sotto la kumo = -1 
KumoFuture | Se SpanA é sopra SpanB = 1<br/>Se SpanA é sotto SpanB = -1
CandleVsSpanA | Se la candela attraversa Span A dal basso verso l'alto = 1<br/>Se la candela attraversa Span A dall'alto verso il basso = -1
CandleVsSpanB | Se la candela attraversa Span B dal basso verso l'alto = 1<br/>Se la candela attraversa Span B dall'alto verso il basso = -1
CandlevsKumo | Se low é sopra la Kumo = 1<br/>Se high e sotto la Kumo = -1
CandleVsTenkan | Se low é sopra la Tenkan = 1<br/>Se high e sotto la Tenkan = -1
CandleVsKijun | Se low é sopra la Kijun = 1<br/>Se high e sotto la Kijun = -1
TenkanVsKumo | Se Tenkan é sopra la Kumo = 1<br/>Se Tenkan e sotto la Kumo = -1
KijunVsKumo | Se Kijun é sopra la Kumo = 1<br/>Se Kijun e sotto la Kumo = -1
TenkanKijunCross | Se Tenkan crossa verso l'alto la kijun = 1<br/>Se Tenkan crossa verso il basso la kijun = -1
TenkanKijunCrossWeak | Se TenkanKijunCross = 1 e Tenkan e kijun sono sotto Kumo = 1<br/>Se TenkanKijunCross = -1 e Tenkan e kijun sono sopra Kumo = -1
TenkanKijunCrossStrong | Se TenkanKijunCross = 1 e Tenkan e kijun sono sopra Kumo = 1<br/>Se TenkanKijunCross = -1 e Tenkan e kijun sono sotto Kumo = -1
TenkanCandleCross | Se Tenkan attraversa una candela green = 1<br/>Se Tenkan attraversa una candela red = -1
KijunCandleCross | Se Kijun attraversa una candela green = 1<br/>Se Kijun attraversa una candela red = -1

# LOGIC
* se NoPosition  :
	* AllSignals :
		* Se(ChikouVsKumoPast = 1  and KumoFuture = 1  and CandleVsSpanA = 1  and CandleVsSpanB  = 1 and CandleKumoOut = 1 ) LongPosition() CandleVsSpanA= 0 CandleVsSpanB= 0 CandleKumoOut= 0
		* Se(ChikouVsKumoPast = -1 and KumoFuture = -1 and CandleVsSpanA = -1 and CandleVsSpanB  = -1 and CandleKumoOut = -1 ) ShortPosition() CandleVsSpanA= 0 CandleVsSpanB= 0 CandleKumoOut= 0
	* StrongCross :
		* Se(ChikouVsKumoPast = 1  and KumoFuture = 1  and TenkanKijunStrongCross = 1 )  LongPosition() TenkanKijunStrongCross = 0
		* Se(ChikouVsKumoPast = -1 and KumoFuture = -1 and TenkanKijunStrongCross = -1 ) ShortPosition() TenkanKijunStrongCross= 0
	* WeakCross :
		* Se(TenkanKijunWeakCross = 1, il minimo della candela al presente = maggiore di tenkan e kijun ) LongPosition() TenkanKijunWeakCross = 0
		* Se(TenkanKijunWeakCross = -1, il massimo della candela al presente = minore di tenkan e kijun ) ShortPosition() TenkanKijunWeakCross = 0
	* BreakoutKumo :
		* Se(CandleVsSpanA = 1, il valore di CandleVsSpanB = 1, il valore di  CandleKumoOut = 1 )  LongPosition() CandleVsSpanA= 0 CandleVsSpanB= 0 CandleKumoOut = 0
		* Se(CandleVsSpanA = -1, il valore di CandleVsSpanB = -1, il valore di  CandleKumoOut = -1 )  ShortPosition() CandleVsSpanA= 0 CandleVsSpanB= 0 CandleKumoOut= 0
	* TwistKumoFutura :
		* Se(KumoFuture = 1 ) LongPosition() KumoFuture = 0
		* Se(KumoFuture = -1 ) ShortPosition() KumoFuture = 0
* se LongPosition :
	* CloseOn and isRoe
		* WeakTenkanClose :
			* Se(CandleCrossTenkan = 1) allora ClosePosition() CandleCrossTenkan = 0
		* TenkanStrongClose :
			* Se(CandleOutTenkan = 1 ) allora ClosePosition() CandleOutTenkan = 0
		* WeakKijunClose :
			* Se(CandleCrossKijun = 1 ) allora ClosePosition() CandleCrossKijun = 0
		* KijunStrongClose :
			* Se(CandleOutKijun = 1  ) allora ClosePosition() CandleOutKijun = 0
		* KumoClose :
			* Se(CandleVsSpanA = -1 || CandleVsSpanB = -1 ) allora ClosePosition()
		* ProfitClose :
			* ClosePosition()
	* StoplossOn and isNotRoe
		* WeakTenkan :
			* Se(CandleCrossTenkan = 1  ) allora ClosePosition() CandleCrossTenkan = 0
		* TenkanStrong :
			* Se(CandleOutTenkan = 1 ) allora ClosePosition()	CandleOutTenkan = 0
		* WeakKijun :
			* Se(CandleCrossKijun = 1 ) allora ClosePosition() CandleCrossKijun = 0
		* KijunStrong :
			* Se(CandleOutKijun = 1 ) allora ClosePosition()  CandleOutKijun = 0
		* KumoWeak :
			* Se(CandleVsSpanA = -1 and CandleVsSpanB = -1 ) allora ClosePosition() 
		* KumoStrong :
			* Se(CandleVsSpanA = -1 and CandleVsSpanA = -1 and CandleKumoOut = -1 ) allora  ClosePosition()
		* Stoploss :
			* ClosePosition()
		
* se ShortPosition :
	* CloseOn and isRoe
		* WeakTenkanClose :
			* Se(CandleCrossTenkan = -1 ) allora ClosePosition() CandleCrossTenkan = 0
		* TenkanStrongClose :
			* Se(CandleOutTenkan = -1 ) allora ClosePosition() CandleOutTenkan = 0
		* WeakKijunClose :
			* Se(CandleCrossKijun = -1 ) allora ClosePosition() CandleCrossKijun = 0
		* KijunStrongClose :
			* Se(CandleOutKijun = -1 ) allora ClosePosition() CandleOutKijun = 0
		* KumoClose :
			* Se(CandleVsSpanA = 1 || CandleVsSpanB = 1 ) allora ClosePosition()
		* ProfitClose :
			* ClosePosition()
	* StoplossOn and isNotRoe
		* WeakTenkan :
			* CandleOutTenkan = -1 ) allora	ClosePosition()	CandleOutTenkan = 0
		* TenkanStrong :
			* Se(CandleCrossTenkan = -1  ) allora ClosePosition() CandleCrossTenkan = 0
		* WeakKijun :
			* Se(CandleCrossKijun = -1 ) allora ClosePosition()  CandleCrossKijun = 0
		* KijunStrong :
			* Se(CandleOutKijun = -1 ) allora ClosePosition()  CandleOutKijun = 0
		* KumoWeak :
			* Se(CandleVsSpanA = 1 and CandleVsSpanB = 1 ) allora ClosePosition() 
		* KumoStrong :
			* Se(CandleVsSpanA = 1  and CandleVsSpanB = 1  and CandleKumoOut = 1  ) allora ClosePosition()
		* Stoploss :
			* ClosePosition()
  	
# PROPERTY
Property | Meaning | Default
------------ | ------------- | -------------
OnlySignal | Send only signal and NO POSITION will be opened | true
TradingLot | Amount di Standard lot da investire | 0.01
MinProfitInPips | Amount min di pips per chiudere la posizione in positivo | 300
StopLossInPips | Amount min di pips per chiudere la posizione in negativo | 250
OpenType | ------------- | ------------- 
AllSignals | OpenType n1 | true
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
NoProfitClose | 7 | false 
StopLossType | ------------- | ------------- 
TenkanWeak | 1 | true
TenkanStrong | 2 | false
KijunWeak | 3 | false
KijunStrong | 4 | false
KumoWeak | 5 | false
KumoStrong | 6 | false
Stoploss | 7 | false
NoStoploss | 8 | false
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

ClosingType | Value | Color
------------ | ------------- | ------------- 
TenkanWeak | 1 | Red
TenkanStrong | 2 | Red
KijunWeak | 3 | Red
KijunStrong | 4 | Red
Kumo | 5 | Red
Profit| 6 | Red
NoProfitClose | 7 | Red

StopLossType | Value | Color
------------ | ------------- | ------------- 
TenkanWeak | 1 | Red
TenkanStrong | 2 | Red
KijunWeak | 3 | Red
KijunStrong | 4 | Red
KumoWeak | 5 | Red
KumoStrong | 6 | Red
Stoploss | 7 | Red
NoStoploss | 8 | Red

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

##### disclaimere : This Bot library is intended to be used as is and does not guarantee any particular outcome or profit of any kind. Use it at your own risk!