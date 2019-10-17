# 목록
* [스코프](#스코프)
* [클로저](#클로저)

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

## 클로저(Closures)
* 함수 내부에 함수를 작성할 때 마다 클로저를 생성(내부에 작성된 함수), 클로저는 차후에 외부함수의 변수로 사용
```
function outerFunction () {
  const outer = 'I see the outer variable!'
  function innerFunction() {
    console.log(outer)
  }
  return innerFunction
}
outerFunction()() // I see the outer variable!
```
### 클로저 함수 목적 두가지
* 사이드 이펙트(side effects) 제어하기
* private 변수 생성하기
#### 클러저로 사이드 이펙트 제어하기
* 함수에서 값을 반활할 때를 제외하고 무언가를 행할 때 사이드 이펙트 발생 ex) ajax, timeout, console.log
```
function (x) {
  console.log('A console.log is a side effect!')
}
```
>보통 Ajax나 timeout과 같이 코드흐름을 방해하는 것들이 신경 쓰일 때 클로저를 활용하여 사이드 이펙트 제어
* 예를들어, 케이크를 만들어 주려고 할때, 케이크를 만드는데 1초가 걸린다면, 1초후에 로깅하는 함수 작성
```
function makeCake() {
  setTimeout(_ => console.log('Made a cake'), 1000)
}
```
* 보다시피, 케이크를 만드는 함수는 사이드 이펙트가 존재합니다. 바로 timeout이죠.
이제는 친구가 케이크의 맛을 선택할 수 있도록 해봅시다. 그렇게 하기 위해선 맛을 추가할 수 있도록 makeCake함수를 작성할 수 있습니다.
```
function makeCake(flavor) {
  setTimeout(_ => console.log('Made a ${flavor} cake!', 1000))
}
```
* 함수를 실행하면, 1초가 지난 즉시 케이크가 만들어진다는 것을 유의해주세요.

makeCake(‘banana’)// Made a banana cake!


그런데 문제가 생겼습니다. 여러분은 케이크의 맛을 알자마자 케이크를 만들고 싶지 않습니다. 맛을 알게 된 후에, 원하는 시점에 케이크를 만들고 싶죠.
이 문제를 해결하기 위해서, 맛의 정보를 담고 있는 prepareCake함수를 작성할 수 있습니다. 그리고 prepareCake함수 내부에서는 클로저인 makeCake을 반환합니다.
이제 여러분이 원하는 시점에 언제든지 반환된 함수를 호출할 수 있고, 호출한 후 1초 뒤에 케이크가 만들어질 겁니다.

```
function prepareCake (flavor) {
  return function () {
    setTimeout(_ => console.log('Made a ${flavor} cake!', 1000))
  }
}
const makeCakeLater = prepareCake(‘banana’)
// And later in your code…
makeCakeLater()
// Made a banana cake!
```
* 이와 같이 클로저를 활용하여 사이드 이펙트를 줄일 수 있습니다. 여러분이 원할 때 내부 클로저를 호출할 수 있는 함수를 만드는 것이죠.
Private 변수와 클로저
잘 아시다시피, 함수 내의 변수는 함수 바깥에서 접근할 수 없습니다. 그 변수들은 접근할 수 없기 때문에, private 변수라고 불립니다.
하지만, 해당 변수들에 접근해야 할 필요가 종종 발생합니다. 이것 또한 클로저를 활용해서 할 수 있죠.
```
function secret (secretCode) {
  return {
    saySecretCode () {
      console.log(secretCode)
    }
  }
}
const theSecret = secret('CSS Tricks is amazing')
theSecret.saySecretCode()
// 'CSS Tricks is amazing'
```
* 해당 예제에서 saySecretCode는 유일하게 secret함수 바깥에서 secretCode를 노출하는 함수(클로저)입니다. 따라서, 이런 함수를 특권 함수(privileged function)라고 부르기도 합니다.

