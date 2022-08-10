발생한 상황:
- vercel로 배포 후 빈화면과 함께 console에 에러가 찍힘

시도한 방안:
* package.json에 homepage를 "."으로 변경 
-> 에러는 사라지고 배경색만 렌더링 됨 = root에 render가 되지 않음

* homepage 경로를 다시 vercel url로 변경 
-> 🎉🎉해결!

해결 방법:
homepage 경로를 배포하려는 경로로 잘 써줘야 한다!