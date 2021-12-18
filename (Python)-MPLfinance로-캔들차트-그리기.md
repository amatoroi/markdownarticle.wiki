
python을 활용한 주가 분석툴을 정리하고자 [프로젝트(Project Bull Market)](https://amatoroi.github.io/project/#2-%EC%A2%85%EB%AA%A9-%EB%B6%84%EC%84%9D%ED%88%B4project-bull-market)을 시작했고, 오늘은 그 3번째이다.

# 캔들차트란?

봉차트는 생김새가 양초처럼 생겨 **캔들차트**라고도 불린다.
캔들차트는 기술적 분석을 위한 가장 기초적인 차트로 활용되는데, 일정기간(보통, 하루) 동안의 

- 시가, **시작(Open)**
- 고가, **최고지점(High)**
- 저가, **최저지점(Low)**
- 끝, **마지막(Close)**  

을 한눈에 표시하는 표기법이다. ~~자세한 설명은 생략한다.~~


# MPLfinance 패키지

솔직히 이번 포스팅은 없을 뻔 했다. **MPL**finance는 **M**at**P**lot**L**ib를 기반으로 금융(주식) 분석을 위한 툴로 재구성한 것인데, 프로그래밍이란 것이 동일한 기능을 구현해도 제작자 별로 방식이 달라서 주석없이 유지보수가 어려운 것 처럼, mplfinance 패키지와 matplotlib를 동시에 사용하는 것 만큼이나 헷갈리는 상황도 없기 때문에...  
개인적으로는 **matplotlib에 충분히 익숙해지기 이전에는 mplfinance를 사용하지 않으려** 했다.

**Long story short**...

"**캔들차트 못 잃어, 캔들차트 쌩으로 그리다 버리는 시간 못 잃어**" 되시겠다.

## 준비물

- Timestamp 형식의 날짜 데이터
- OHLCV 데이터셋

[프로젝트(Project Bull Market)](https://amatoroi.github.io/project/#2-%EC%A2%85%EB%AA%A9-%EB%B6%84%EC%84%9D%ED%88%B4project-bull-market)의 가격 정보는 기본적으로 위 형식을 채택하고 있어 별도의 준비가 필요하진 않았다.

단, 주가정보가 일 단위 OHLCV 데이터셋을 기초로 함에 따라, 일봉 뿐 아니라 **주봉, 월봉, 년봉을 그리기 위해서는 데이터의 재가공이 필요**하며, 다양한 방법이 있겠지만, pandas의 Groupby를 사용하기로 결정했다. 자세한 설명은 [이 포스팅](https://amatoroi.github.io/computingskill/pandas-groupby/)을 참고하기 바란다.

## 데이터셋 재가공

재가공 함수는 [프로젝트 Bull Market, Ep. 1의 주가정보 스크래핑](https://amatoroi.github.io/projbullmrkt/    projbullmrkt-ep1/) 결과를 기본으로 하며, flagType 값을 'Day', 'Week', 'Month', 'Year' 중 하나를 선택했을     때, 해당 기간의 첫번째 날짜를 대표 날짜로 선정하여 OHLCV 데이터셋을 반환한다.

<script src="https://gist.github.com/amatoroi/d25b9eb600ab9fb84b7a1be89684c98d.js"></script>

# 캔들차트 예제

```python
# -*- coding:UTF-8 -*-
import ProjBullMrkt as bmk
import mplfinance as mpf

### 시각화를 위한 기초 정보 ###
name = '유한양행'             # 종목명
candleFlag = 'Day'            # 캔들차트 타입
###############################

ticker = bmk.GetTicker(name)                    # Ep. 1 참고, 종목코드 찾기
pdata = bmk.GetPriceList(ticker)                # Ep. 1 참고, 주가정보 데이터셋 만들기
ohlcv = bmk.GetOhlcvData(pdata, candleFlag)     # 캔들차트용 데이터셋 만들기

# 분석에 사용할 기간을 설정(이번에는 간단히 최근 60개)
ohlcv = ohlcv.tail(60)

# 캔들차트를 위한 설정
xFormatDict = {'Year':'%Y','Month':'%Y-%m','Week':'%Y-%m', 'Day':'%Y-%m-%d'}
kwargs = dict(type = 'candle', ylabel='', ylabel_lower='', \
              datetime_format = xFormatDict[candleFlag], xrotation= 10)
mc = mpf.make_marketcolors(up='r', down='b', inherit=True)
s  = mpf.make_mpf_style(marketcolors=mc)

# 캔들차트 그리기
mpf.plot(ohlcv, **kwargs, style=s)
mpf.show()
```

![img](https://amatoroi.github.io/assets/articleImg/projbullmrkt_candle.png)

### 다음 숙제

> 차트 그리기의 목적은 분석에 있음에 따라, 다양한 분석 데이터를 함께 시각화해야 한다.  
> 이에, 지난 Ep. 2의 함수도 캔들차트의 타입에 맞춰 데이터 그룹핑이 반영되어야 한다.