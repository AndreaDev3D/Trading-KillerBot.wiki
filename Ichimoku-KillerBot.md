>[HOME](https://github.com/AndreaDev3D/Trading-KillerBot)  | [CONDITION](#CONDITION) | [PROPERTY](#PROPERTY) | [LOGIC](#LOGIC) | [TYPE](#TYPE) | [SCREENSHOT](#SCREENSHOT)

# CONDITION
Condition | Meaning 
------------ | ------------- 
ChikouVsKumoPast | Se la Chikou e sopra la kumo Passata = 1<br/>Se la Chikou e sotto la kumo Passata = -1 
KumoFuture | Se SpanA Futura é sopra SpanB Futura  = 1<br/>Se SpanA Futura  é sotto SpanB Futura = -1
KumoFutureCross | Se SpanA Futura attraversa  SpanB Futura dal basso verso l'alto = 1<br/>Se SpanA Futura attraversa  SpanB Futura dall'alto verso il basso = -1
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
* OpenType  :
	* AllSignals :
		* Se(ChikouVsKumoPast = 1  AND KumoFuture = 1  AND CandlevsKumo = 1 )<br/>**LONG** AND CandleVsSpanA= 0 CandleVsSpanB= 0 CandlevsKumo= 0
		* Se(ChikouVsKumoPast = -1 AND KumoFuture = -1 AND CandlevsKumo = -1 )<br/>**SHORT** AND CandleVsSpanA= 0 CandleVsSpanB= 0 CandlevsKumo= 0
	* StrongCross :
		* Se(ChikouVsKumoPast = 1  AND KumoFuture = 1  AND TenkanKijunCrossStrong = 1 AND CandleVsTenkan = 1 AND CandleVsKijun = 1 )<br/>**LONG** AND TenkanKijunCrossStrong = 0
		* Se(ChikouVsKumoPast = -1 AND KumoFuture = -1 AND TenkanKijunCrossStrong = -1 AND  CandleVsTenkan = -1 AND CandleVsKijun = -1  )<br/>**SHORT** TenkanKijunCrossStrong = 0
	* WeakCross :
		* Se(TenkanKijunCrossWeak = 1 AND CandleVsTenkan = 1 AND CandleVsKijun = 1)<br/>**LONG** AND TenkanKijunCrossWeak = 0
		* Se(TenkanKijunCrossWeak = -1 AND CandleVsTenkan = -1 AND CandleVsKijun = -1)<br/>**SHORT** AND TenkanKijunCrossWeak = 0
	* BreakoutKumo :
		* Se(CandlevsKumo = 1 )<br/>**LONG** AND CandleVsSpanA = 0 CandleVsSpanB = 0 CandlevsKumo = 0
		* Se(CandlevsKumo = -1 )<br/>**SHORT** AND CandleVsSpanA = 0 CandleVsSpanB = 0 CandlevsKumo = 0
	* TwistKumoFutura :
		* Se(KumoFuture = 1 AND KumoFutureCross = 1)<br/>**LONG** AND KumoFuture = 0 AND KumoFutureCross = 0
		* Se(KumoFuture = -1 AND KumoFutureCross = -1)<br/>**SHORT** AND KumoFuture = 0 AND KumoFutureCross = 0

* CloseType AND isRoe
	* TenkanWeak :
		* **LONG** : Se(TenkanCandleCross = -1) allora CLOSE AND TenkanCandleCross = 0
		* **SHORT**: Se(TenkanCandleCross = 1 ) allora CLOSE AND TenkanCandleCross = 0
	* TenkanStrong :
		* **LONG** : Se(CandleVsTenkan = -1 ) allora CLOSE AND CandleVsTenkan = 0
		* **SHORT**: Se(CandleVsTenkan = 1 ) allora CLOSE AND CandleVsTenkan = 0
	* KijunWeak :
		* **LONG** : Se(KijunCandleCross = -1 ) allora CLOSE AND KijunCandleCross= 0
		* **SHORT**: Se(KijunCandleCross = 1 ) allora CLOSE AND KijunCandleCross= 0
	* KijunStrong :
		* **LONG** : Se(CandleVsKijun = -1  ) allora CLOSE AND CandleVsKijun = 0
		* **SHORT**: Se(CandleVsKijun = 1 ) allora CLOSE AND CandleVsKijun = 0
	* Kumo :
		* **LONG** : Se(CandleVsSpanA = -1 OR CandleVsSpanB = -1 ) allora CLOSE
		* **SHORT**: Se(CandleVsSpanA = 1 OR CandleVsSpanB = 1 ) allora CLOSE
	* ProfitClose :
		* **LONG** : CLOSE
		* **SHORT**: CLOSE
* StopLossType
	* TenkanWeak :
		* **LONG** : Se(TenkanCandleCross = -1  ) allora CLOSE AND TenkanCandleCross = 0
		* **SHORT**: Se(TenkanCandleCross = 1  ) allora CLOSE AND TenkanCandleCross = 0
	* TenkanStrong :
		* **LONG** : Se(CandleVsTenkan = -1 ) allora CLOSE  ANDCandleVsTenkan = 0
		* **SHORT**: Se(CandleVsTenkan = 1 ) allora	CLOSE AND CandleVsTenkan = 0
	* KijunWeak :
		* **LONG** : Se(KijunCandleCross = -1 ) allora CLOSE AND KijunCandleCross= 0
		* **SHORT**: Se(KijunCandleCross = 1 ) allora CLOSE AND  KijunCandleCross= 0
	* KijunStrong :
		* **LONG** : Se(CandleVsKijun = -1 ) allora CLOSE AND CandleVsKijun = 0
		* **SHORT**: Se(CandleVsKijun = 1 ) allora CLOSE AND CandleVsKijun = 0
	* KumoWeak :
		* **LONG** : Se(CandleVsSpanA = -1 AND CandleVsSpanB = -1 ) allora CLOSE 
		* **SHORT**: Se(CandleVsSpanA = 1 AND CandleVsSpanB = 1 ) allora CLOSE 
	* KumoStrong :
		* **LONG** : Se(CandleVsSpanA = -1 AND CandleVsSpanB = -1 AND CandlevsKumo = -1 ) allora  CLOSE
		* **SHORT**: Se(CandleVsSpanA = 1  AND CandleVsSpanB = 1  AND CandlevsKumo = 1  ) allora CLOSE
	* Stoploss :
		* **LONG** : CLOSE
		* **SHORT**: CLOSE
  	
# PROPERTY
Property | Meaning | Default
------------ | ------------- | -------------
OnlySignal | Send only signal AND NO POSITION will be opened | true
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
AllSignals | 1 | Green
WeakCross | 3 | Orange
StrongCross | 2 | Red
KumoBreakout | 4 | Yellow
KumoTwistFutura | 5 | Blue

CloseType | Value | Color
------------ | ------------- | ------------- 
TenkanWeak | 1 | LightSalmon
TenkanStrong | 2 | Salmon
KijunWeak | 3 | LightBlue
KijunStrong | 4 | Blue
Kumo | 5 | Yellow
Profit| 6 | Green

StopLossType | Value | Color
------------ | ------------- | ------------- 
TenkanWeak | 1 | LightSalmon
TenkanStrong | 2 | Salmon
KijunWeak | 3 | LightBlue
KijunStrong | 4 | Blue
KumoWeak | 5 | Yellow
KumoStrong | 6 | Orange
Stoploss | 7 | Red

# SCREENSHOT
TenkanKijunCrossWeak **LONG**
![TenkanKijunCrossWeak](https://image.prntscr.com/image/j4KR3Y2JSzqaVZr9U2CRTA.jpg)

TenkanKijunCrossWeak **SHORT**
![TenkanKijunCrossWeak](https://image.prntscr.com/image/pf3joOwjQ3qimTggW9GRmw.jpg)

TenkanKijunCrossStrong **SHORT**
![TenkanKijunCrossStrong](https://image.prntscr.com/image/XfOxfqasQkGgKoFAvgyFKA.jpg)

TenkanKijunCrossStrong **LONG**
![TenkanKijunCrossStrong](https://image.prntscr.com/image/XFrVKNvwTYqw-DDJJiwbJA.jpg)

TenkanStrongClose **LONG**
![TenkanStrongClose](https://image.prntscr.com/image/xq5g-BZoQpCU3TMALHUE-w.jpg)

TenkanStrongClose **SHORT**
![TenkanStrongClose](https://image.prntscr.com/image/77SdxxU1QtWmIhaCEQ1OWw.jpg)

TenkanWeakClose **LONG**
![TenkanWeakClose](https://image.prntscr.com/image/zYz84N5DSyuzYs_mtoEw7Q.jpg)

TenkanWeakClose **SHORT**
![TenkanWeakClose](https://image.prntscr.com/image/k4lFYrOwT3a3AethKLWAqA.jpg)

# HOW TO INSTALL
WIP

# DOWNLOAD
>[Ichimoku KillerBot.ex5](https://github.com/AndreaDev3D/Trading-KillerBot/raw/master/MT5%20Bot/Ichimoku%20KillerBot.ex5)

##### disclaimere : This Bot library is intended to be used as is AND does not guarantee any particular outcome or profit of any kind. Use it at your own risk!