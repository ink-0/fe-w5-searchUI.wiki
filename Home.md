Welcome to the fe-w5-searchUI wiki!
# To do list 

> 1. 이전 코드 불러오기 (환경 세팅)
  * 라우터 폴더 만들기
  * 서버 폴더 구조 정리

2. 추천 검색어 데이터 불러오기
  * 불러오는 방식 select

3. 검색창 인기 검색어 순위 노출
  * 검색어 클릭 시 순위 노출
  * focus 시 인기검색어 쇼핑 키워드 노출
  * 검색어 입력 시 순위 사라짐

3. 검색어 추천 
  * 서버에서 데이터 가져오기 
  * 1초 이상 글자를 입력하지 않는 조건 추가
  * 글자 추가/삭제 시 모두 완성 

4. UI
  * 글자 하이라이트
  * 키보드 방향키 위/아래 이동 시 자동완성 글자 선택 

선택사항 

5. 최근 검색한 키워드 노출 

fetch('https://jsonplaceholder.typicode.com/todos/1')
  .then(response => response.json())
  .then( (json)=> {
    setTimeout(() => {
      console.log(json);
      setTimeout( () => {
        console.log(json.title);
      },2000);
    },1000);
  })


const data = [1,2,3,4,5];

function foo() {
 for (let v of data) {
    new Promise( (resolve) => {
        setTimeout(()=> {
           resolve(v);
        }, 2000);
   }).then( (result) => console.log(result));
 }
}




