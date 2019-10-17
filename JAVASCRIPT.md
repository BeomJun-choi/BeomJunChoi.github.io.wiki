# 목록
* 스코프
* 클로저

***

## 스코프
* 자바스크립트에서 스코프란 어떤 변수들에게 접근할수 있는 지를 정의, 스코프에는 두가지 종류, 전역 스코프(global scope)/지역스코프(local scope)
### 전역 스코프(Global Scope)
* 변수가 함수 바깥이나 중괄호({}) 바깥에 선언된다면, 전역스코프에 해당 전역변수를 선언하면, 코드 모든곳에서 해당 변수 사용가능(함수)
```
const hello = 'hello';
function sayHello(){
    console.log(hello);
}
console.log(hello);
sayHello();
```
### 지역 스코프(Local Scope)
* 특정부분에서만 사용, 함수 스코프(function scope)와 블록스코프(block scope)
#### 함수 스코프(Function Scope)
* 함수내부에서 변수를 선언한다면, 그 변수는 내부에서만 접근 가능
```
function sayHello(){
    const hello = 'Hello World';
    console.log(hello);
}
sayHello();
console.log(hello);//error
```
#### 블록 스코프(Block Scope)
* 중괄호({})내부에서 const 또는 let으로 변수를 선언하면, 그 변수들은 중괄호 블록 내부에서만 접근
```
{
  const hello = 'Hello CSS-Tricks Reader!'
  console.log(hello) // 'Hello CSS-Tricks Reader!'
}
console.log(hello) // Error, hello is not defined
```





