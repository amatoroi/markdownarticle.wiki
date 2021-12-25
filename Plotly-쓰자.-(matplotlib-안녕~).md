이런저런 검색 도중에 유레카와 허탈함을 동시에 겪는 오래간만의 감정을 느꼈다.  
matplotlib는 매우 강력크하지만 예쁘게 그리기에는 손이 많이 가고,  
python의 태생적 특성 상 생기고 없어지는 기능이 많고 다양한 요구에 대응해야 하기에 설명은 부족하기 나름이다.

비슷하게 설명은 부족하며, 미래를 장담하긴 어렵겠지만,  
`plotly`가 훨씬 편하고 좋다. 두 말하지 않으련다. 참고하는 기존 코드가 없다면, **plotly를 써라**.  

d3.js가 무엇인지 모르겠지만, 기반으로 만들어졌다고 한다.  
자바스크립트가 무엇인지 모르겠지만, 웹에 적용이 편리하다고 한다.  
웹 프레임워크가 무엇인지 모르겠지만, `flask` 기반의 웹 프레임워크 `dash` 패키지를 함께 제공한다고 하니 대쉬보드 형식으로 활용할 계획인 나에게는 딱 이었다.

[![plotly](https://plotly.com/all_static/images/graphing_library_dark.svg){: width = "70%" height = "70%"}](https://plotly.com)

matplotlib를 바라본 나는,  
**처음엔**, 이 짓을 해서 겨우 이정도 멋진 시각화라면 안 쓰는 것이...
**조금 지나곤**, 기능은 무진장 많아서 다양한 분야에서 잘 쓸 수도 있겠다.  
였는데...

> Plotly는, matplotlib 씹어먹겠다. 

# 선택의 시간

ver. 5.5.0 기준으로 plotting 방법은 2 가지 이다.

1. express, `import plotly.express`, 빠르고 간편하게 사용
2. graph_objects, `import plotly.graph_objects`, 각종 세부설정 변경 **예정**

두 방식 모두 매우 간단하기 때문에(graph_objects에서 기타 설정을 하지 않으면 express 임으로), 지금 당장 보고자료 만들기 위해서 사용할 것이 아니라면, `Graph_Objects`를 쓰도록 하자.{: .notice--info}

왠만한 강좌보다 필요한 도표의 [**sample을 Copy, Paste & Modify 해야겠지?**](https://plotly.com/python/)

위 링크의 샘플 중 하나를 들어서 단순한 시각화 결과만 보자.  
어플리케이션이 매우 다양하지만, matplotlib와의 큰 차이를 한번에 설명하긴 어렵다. plotly의 지향점이 **쉽고 간편하게** 라는 것 만 알아줬으면 한다.

```python
banana = ["Apples","Apples","Apples","Oranges", "Bananas"] # 데이터 확보
counts = ["5","10","3","10","5"]                           # 데이터 확보

# 여기서 부터 총 5줄로 다음의 시각화가 가능하다는 것
import plotly.graph_objects as go

fig = go.Figure()
fig.add_trace(go.Histogram(histfunc="count", y=counts, x=banana, name="count"))
fig.add_trace(go.Histogram(histfunc="sum", y=counts, x=banana, name="sum"))

fig.show()
```

결과:  
![plot](https://amatoroi.github.io/assets/articleImg/plotly.png)