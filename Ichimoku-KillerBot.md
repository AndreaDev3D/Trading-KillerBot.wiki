>[HOME](https://github.com/AndreaDev3D/Trading-KillerBot)

# LOGIC
* se NoPosition:
	* Long:
		* Se (Low > (SpanA e SpanB)) and (chiku > (SpanAPast e SpanBPast)) and (SpanAFuture > SpanBFuture)
		* Se (Tenkan > kijun) and both > (spanA > spanB) and (chiku > (SpanAPast e SpanBPast)) and (SpanAFuture > SpanBFuture)
	* Short:
		1. Se (High < (SpanA e SpanB)) and (chiku < di (SpanAPast e SpanBPast)) and (SpanAFuture < SpanBFuture)
		1. Se (Tenkan < kijun) and both < (spanA and spanB) and (chiku < (SpanAPast e SpanBPast)) and (SpanAFuture < SpanBFuture)
 
* se Long  :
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
		
* se Short  :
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
NotificationEnable | Se `true` il bot invia aggiornamenti su posizioni e deal  | true

# TYPE
* OpenType
	* 3Signals = 1
	* StrongCross = 2
	* WeakCross = 3
	* BreakoutKumo = 4
	* TwistKumoFutura = 5

* ClosingType
	* WeakTenkan = 1
	* TenkanStrong = 2
	* WeakKijun = 3
	* KijunStrong = 4
	* Kumo = 5
	* Profit= 6

* StopLossType
	* WeakTenkan = 1
	* TenkanStrong = 2
	* WeakKijun = 3
	* KijunStrong = 4
	* KumoWeak = 5
	* KumoStrong = 6
	* Stoploss= 7

# HOW TO INSTALL
WIP

# DOWNLOAD
>[Ichimoku KillerBot.ex5)](https://github.com/AndreaDev3D/Trading-KillerBot/raw/master/MT5%20Bot/Ichimoku%20KillerBot.ex5)

##### disclaimere : This Bot library is intended to be used as is and does not guarantee any particular outcome or profit of any kind. Use it at your own risk!