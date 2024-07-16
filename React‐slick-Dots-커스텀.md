### 개요
React-Slick을 이용할때 dots을 커스텀 해야하는 상황이 왔습니다.
React-Slick 같은 경우 dots을 활성화 시키면 li class에 slick-active가 자동으로 들어갑니다.
기본 css 모듈을 사용할 경우 li.slick-active button 해서 간단하게 작업을 할 수 있었지만
꼬순내의 프로젝트 같은경우 tailwindcss로 만 사용해서 작업을 하고 싶었습니다.
@layer을 사용해서 작업을 할 경우 간단하게 작업을 할 수 있지만 @layer을 사용하지 않고 작업하고 싶었기 때문에 API을 훑어 보았습니다.


### 해결방안
React-Slick API Docs을 읽어보면 appendDots와 dotclass, customPaging을 적절히 섞으면 해결할 수 있을것 같았습니다.

appendDots에서 dots을 인자로 받아오면 해당 React.ReactNode가 들어오고 콘솔로 찍어보니 배열로 담겨져 있고 props로 className과 children이 반환되는것을 볼 수 있었습니다.

가져온 dots을 이용해서 tailwindcss의 group을 부여해주었고

```
        appendDots={(dots: any[]) => {
          return (
            <>
              <ul className="flex items-center justify-center gap-2">
                {dots.map((item, index) => {
                  return (
                    <li key={index} className={`group ${item.props.className}`}>
                      {item.props.children}
                    </li>
                  );
                })}
              </ul>
            </>
          );
        }}
```

customPaging을 이용해서 부모의 group에 slick-active가 존재할 경우 스타일을 다르게 주는것으로 해결하였습니다.
```
        customPaging={() => (
          <button className="size-3 rounded-full bg-slate-500 group-[.slick-active]:bg-black"></button>
        )}
```

dotsClass 같은 경우 클래스가 겹치면 스타일이 망가질수 있기 때문에 "" 빈 문자열로 전달해서 class을 지웠습니다.


![image](https://github.com/user-attachments/assets/be78e0dc-79dc-4a7d-a0dc-0aa6b0a19703)


***

참고 문서
https://react-slick.neostack.com/docs/api