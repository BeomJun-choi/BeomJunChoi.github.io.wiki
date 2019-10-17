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
#### 블록 스코프(Block Scope)
* 함수가 함수 선언식(function declaration)으로 선언되면, 현재 스코프의 최상단으로 호이스팅(hoist)
```
sayHello();
function sayHello () {
  console.log('Hello CSS-Tricks Reader!')
}
// This is the same as the code above
function sayHello () {
  console.log('Hello CSS-Tricks Reader!')
}
sayHello();
```
* 함수가 함수 표현식(function expression)으로 선언되면, 함수는 현재 스코프의 최상단으로 호이스팅 되지 않음.
```
sayHello();
const sayHello = function() {
	console.log('hello')
}
```
* 함수는 서로의 스코프에 접근할 수 없다(함수들이 각각 선언되었을 때, 서로의 스코프에는 접근할수 없다)
```
function first () {
  const firstFunctionVariable = 'I’m part of first'
}
function second () {
  first()
  console.log(firstFunctionVariable) // Error, firstFunctionVariable is not defined
}
```
#### 네스팅된 스코프(Nested scopes)
* 함수가 다른 함수내부에서 정의되었다면, 내부 함수는 외부함수의 변수에 접근할수 있음.
* 이런 행동을 렉시컬 스코핑(lexical scoping) 하지만, 외부 함수는 내부함수의 변수에 접근할수 없다.
```
function outerFunction () {
  const outer = 'I’m the outer function!'
    
  function innerFunction() {
     const inner = 'I’m the inner function!'
     console.log(outer) // I’m the outer function!
  }
    
  console.log(inner) // Error, inner is not defined
}
```
> 스코프가 어떻게 동작하는지 그림을 그려보자면, 취조실 특수 유리(단방향 투과성 유리)를 상상하시면 됩니다. 여러분이 바깥을 바라볼 수는 있지만, 바깥에 있는 사람들은 여러분을 볼 수 없죠.




