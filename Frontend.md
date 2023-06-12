### (해결) 리액트 링크 이동
- 문제
  - 버튼을 클릭하면 url은 이동하나 페이지는 이동 안함
- 원인
  - route들의 정보 넣어둔 RouteMain 컴포넌트 import 안함...
  - routes 는 < BrowserRouter >로 감싸주어야 함
  - Header와 Main 의 최상단에 RouteMain 컴포넌트 넣어주니 에러발생 
     > cannot read properties of null (reading 'classlist') 
- 해결
  - header와 main에서 공통으로 사용하므로 최상단에 BrowserRouter 사용
  - RouteMain 컴포넌트에서 Main 컴포넌트 호출하므로 중복으로 넣지말자
```javascript
<BrowserRouter>
    <div className="header">
        <Header />
    </div>
    <div className="main">
        <RouteMain />
    </div>
</BrowserRouter>
```
- 참고
  - 웹페이지 링크 a 태그 : 클릭 시 페이지 새로 고침
  - Link 컴포넌트 : History API를 통해 브라우저 주소의 경로만 바꿈

### (해결) 클러스터 클릭하면 해당데이터로 차트 그리기
- 문제
  - 클러스터 클릭하면 그래프 누적해서 아래로 계속 그려짐
  - 최초 랜더링 시 그래프 껍데기만 나오게 하고싶음
- 해결
  - 그래프 그린 후 return destroy
  - 급가속 등 정보가 들어있는 오브젝트의 상태(길이로 판단)에 따라 옵션 나눠서 그림

### (해결) 날짜를 바꾸면 클러스터가 겹침
- 문제
  - 리액트에서 날짜 선택 후 조회하면 처음 랜더링 OK
  - 날짜변경해서 조회 누르면 기존 데이터 위에 추가로 클러스터 생성되어 중복으로 그려짐
- 원인
  - 맵을 최초 랜더링 시 한번만 그리게 해놓고 
  - 마커만 계속 랜더링 시켜서
  - 기존맵이 그대로 남아있는 상태에서 마커가 찍힘
- 해결
  - 맵이 랜더링 되는 시점과 마커 랜더링 되는 시점 분리
  - 마커 랜더링 되기전에 맵을 다시 불러옴
```javascript
let [map, setMap] = useState();

useEffect(() => {
   kakao.maps.load(() => {
//        ... 지도 그리기...
   }
}, [probs.prev]);

useEffect(() => {
//       ... 마커 그리기...
  
}, [probs.next]);
```

### (해결) 백엔드와 리액트의 데이터 전송 문제 
- 문제 
  - 리액트에서 필요한 날짜 요청하면 백엔드에서 받아서 해당 데이터(json) 리턴하도록 되어있는데
  - 리액트에서 필요한 날짜 요청하면 백엔드 RequestBody에서 날짜 받는거는 확인했음 (콘솔창)
  - 리액트로 다시 response 넘어오는 거는 확인했는데
  - 간혹 데이터를 안들고옴.. (새로고침 계속 누르다 보면 다시 데이터를 가지고 옴...-_-...)
- 원인
  - 파이썬에서 csv 파일 생성할 때 숫자 타입으로 db에 저장함
  - 백엔드에서는 entity string으로 받으나 저장될때 01,02,03 이 아니라 1, 2, 3의 형태로 저장 됨
  - 리액트에서 날짜 요청 보낼때는 날짜 String을 substring해서 보내서 01, 02 형태로 요청
  - db에서 데이터 찾을때 01 != 1 이 다르므로 해당 정보 없음
  - 리액트에서 받을 수 있는 정보가 없음
- 해결
  - 리액트에서 요청할때 숫자로 요청 01 -> 1
```javascript
...
{ "year": parseInt(targetDt.substring(2,4)),
  "month": parseInt(targetDt.substring(5,7)),
  "day": parseInt(targetDt.substring(8,10)), }
...
```
- 나중에 할일
  - 파이썬에서 csv 파일 생성할 때 문자열로 생성하자!

### (해결) kakao.maps.LatLng is not a constructor 
- 문제 
  - `npm start` 로 리액트 페이지 처음 띄울때 카카오맵 못가져와서 에러 발생
- 해결
  - index.html에 스크립트 맵 api키뒤에 `&autoload=false` 추가
  - 처음 랜더링 시점에 기본맵만 그리고 (kakao.maps.load(() => {})
  - 백엔드에서 데이터 받으면 클러스터 그리는 훅 만들기
