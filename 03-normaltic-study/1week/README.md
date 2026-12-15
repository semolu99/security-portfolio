# 1week
1주차 과제 및 공부 내용

## 1. SSS
### Server-side script(서버 사이드 스크립트)란?
웹에서 사용되는 스크립트 언어 중 서버 사이드에서 실행되는 스크립트 언어를 말한다.

### 대표적인 서버 사이드 스크립트 언어
- ASP/ASP.net
- C
- 자바
- 자바스크립트
- PHP
- 펄
- 파이썬
- 루비
- Node.js

### Web Server란?
> 클라이언트(사용자)가 웹 브라우저를 통해 요청을 보내면 정적인 페이지를 반환하는 프로그램

단순한 HTML문서, CSS, JavaScript, 이미지, 파일등 즉시 응답가능한 컨텐츠를 반환한다.<br>
따라서 클라이언트가 누구라도 동일한 내용을 반환함 이를 정적(Static) 웹이라고 한다.

사용자에 따라 동적인(Dynamic) 웹 페이지를 보여주기 위해 SSS를 사용하여 WAS를 만들어 같이 운용한다.

### Web Application Server란?
> 인터넷 상에서 HTTP 프로토콜을 통해 사용자 컴퓨터나 장치에 애플리케이션을 수행하는 미들웨어
> 주로 동적 서버 컨텐츠를 수행하는 프로그램으로 데이터베이스 서버와 같이 동작하기도 함

특정 요청을 받으면 미리 약속된 프로그램을 실행하고 그 결과물을 사용자에게 전달하는 목적을 가진다.<br>
요청에 따라 코드를 실행하는 엔진이 WAS의 원형

대표적인 WAS의 종류로는 Tomcat, Apache등이 존재한다.

WAS만 운용한다면 서버가 Off상태가 될 경우 메모리나 임시파일이 삭제될 위험이 있어 데이터베이스를 같이 운용한다.

## 2. 6_homework
src 내부 파일은 총 3가지로 calc.php, index.php, result.php가 존재한다.<br>
그중 index.php만 작성이 완료된 상태였으며, calc.php와 result.php를 완성하는 것이 목적으로 서버 개발의 경험을 익히는 단계로 생각된다.

`Burp Sutie`를 이용해 동작을 확인하고 계속 작업을 진행할 예정

### 동작 확인
![페이지](./img/0-homework-page.png)

index.php에 접근하여 수량을 입력하고 Burp Sutie에 전송된 내역을 확인한다.

![요청](./img/1-request.png)

요청 파라미터에 모든 값을 넣어서 calc.php 보내는 것을 확인

### calc.php
```php
<?php
	// 계산 코드를 작성해보세요

	// (1) GET으로 넘어오는 데이터 변수로 저장!
	$kimbap_price = $_GET['kimbap_price'];
	$kimbap_count = $_GET['kimbap_count'];
	$ramen_price = $_GET['ramen_price'];
	$ramen_count = $_GET['ramen_count'];
	$tteokbokki_price = $_GET['tteokbokki_price'];
	$tteokbokki_count = $_GET['tteokbokki_count'];
	// (2) 계산 처리
	$kimbap_sum = $kimbap_price * $kimbap_count;
	$ramen_sum = $ramen_price * $ramen_count;
	$tteokbokki_sum = $tteokbokki_price * $tteokbokki_count;

	// (3) 페이지 이동
	header('location: result.php?kimbap_count='.$kimbap_count.'&kimbap_sum='.$kimbap_sum . '&ramen_count='.$ramen_count.'&ramen_sum='. $ramen_sum. '&tteokbokki_count='.$tteokbokki_count.'&tteokbokki_sum='.$tteokbokki_sum);
?>
```
요청으로 넘어오는 값을 `$_GET`을 통해 변수로 저장하고 계산한 뒤 페이지 이동을 처리하였다.<br>
IDE로 작업하면서 PHP코드에서 이동을 `redirection`과 유사한 함수를 사용할 것으로 판단하여 `re`로 시작하는 함수들을 찾아봤으나 없었다.<br>
스터디 자료를 찾아본 결과 반환값의 `header`를 통해 `location`을 지정하여 이동 시킨다는 것을 알아내어 적용하였다.

### result.php
```php
<?php
	// 변수 세팅
	$kimbap_sum = $_GET['kimbap_sum'];
	$kimbap_count = $_GET['kimbap_count'];
	$ramen_sum = $_GET['ramen_sum'];
	$ramen_count = $_GET['ramen_count'];
	$tteokbokki_sum = $_GET['tteokbokki_sum'];
	$tteokbokki_count = $_GET['tteokbokki_count'];
?>
<html>
	<h1>주문 완료</h1>
	<h2>주문 내역</h2>
	<?php
	// 출력 예시
	echo "<p>김밥 " . $kimbap_count . "개 : " . $kimbap_sum . "원</p>";
	echo "<p>라면 " . $ramen_count . "개 : " . $ramen_sum . "원</p>";
	echo "<p> 떡볶이 " . $tteokbokki_count . "개 : " . $tteokbokki_sum . "원</p>";

	?>
	<h2>총 가격 : <?php echo $kimbap_sum + $ramen_sum + $tteokbokki_sum ?> 원</h2>
</html>
```
변수를 다시 지정하며, 출력 예시를 사용해 완성했다.
![Result](./img/2-result.png)

### 보완점
추가적으로 보완할만한 부분을 간단하게 작성.
- 현재는 주소창의 값을 변경함에 따라 웹페이지가 바뀐다는 점
- 매 페이지마다 변수 넘기고, 다시 선언하는 부분이 불편하다는 점

## 7_homework2
src 내부 파일은 총 3가지로 calc.php, index.html, result.php가 존재한다.<br>
모두 내부는 비어있는 상태이며, 계산기 웹사이트를 완성하는 것이 목적으로 서버 개발의 경험을 익히는 단계로 생각된다.

### index.html
```html
<html>
    <h1>계산기</h1>
    <form action="calc.php" method="GET">
        <table border="1">
            <tr>
                <th>Number</th>
                <th><input type="number" name="number1"></th>
            </tr>
            <tr>
                <th>연산자</th>
                <th><input name="operator"></th>
            </tr>
            <tr>
                <th>Number</th>
                <th><input type="number" name="number2"></th>
            </tr>
        </table>
        <input type="submit" value="계산">
    </form>
</html>
```
프론트 언어는 간단하게만 익혀둔 상태라 스터디 자료를 참고 많이하여 완성하였다.
![index](./img/3-index.png)

### calc.php
계산을 진행하는 로직으로 이런 경우 `if문`을 사용하기보단 `switch문`을 사용하는 것을 더 선호하여 `switch문`으로 작성
```php
<?php
    $number1 = $_GET['number1'];
    $operator = $_GET['operator'];
    $number2 = $_GET['number2'];

    switch($operator) {
        case '+':
            $result = $number1 + $number2;
            $operator = 0;
            break;
        case '-':
            $result = $number1 - $number2;
            $operator = 1;
            break;
        case '*':
            $result = $number1 * $number2;
            $operator = 2;
            break;
        case '/':
            $result = $number1 / $number2;
            $operator = 3;
            break;
    }

    header('location: result.php?number1='.$number1.'&operator='.$operator.'&number2='.$number2.'&result='.$result);
?>
```
로직의 문제점이라면 예상외의 값이 들어올 경우 처리하는 예외 처리 방안이 부족하다하는 점이 있지만, 간단하게 실습을 진행하고자 위와같이 작성하였다.

### result.php
```php
<?php
    $number1 = $_GET['number1'];
    $operator = $_GET['operator'];
    $number2 = $_GET['number2'];
    $result = $_GET['result'];
?>
<html>
    <h1>계산기 결과</h1>
    <form action="/index.html" method="GET">
        <h2>식 :
        <?php echo $number1;
        switch($operator){
            case 0:
                echo ' + ';
                break;
            case 1:
                echo ' - ';
                break;
            case 2:
                echo ' * ';
                break;
            case 3:
                echo ' / ';
                break;
        };
        echo $number2
        ?> =<h2>
        <h2>결과 값 : <?php echo $result ?></h2>
        <button>처음으로</button>
    </form>
</html>
```
result의 경우 연산자를 그대로 넘기게 된다면, 특수문자가 url인코딩된 것 인지 아닌지 알 수 없어 연산자를 보여줄 수 없는 문제가 발생하여,<br>
연산자를 각 숫자로 변환하고 다시 전환하는 과정을 가졌다.
![result](./img/4-result.png)

추가로 처음으로 버튼을 만들어서 index.html로 복귀하는 기능을 추가해보았다.

### 보완점
- 예외처리가 필요하다.
- 동일하게 주소창의 값을 변경하면 내용도 바뀐다.
- 변수 선언이 계속된다.

## 마무리
4번째 숙제인 커뮤니티 만들기는 진행중이지만, 프레임워크 없이 만들다보니 역시 어려운 점이 많은 듯하고,<br>
AI활용을 안하고 작업하니까 처음 서버를 만들던 기억이 떠올라 간만에 흥미를 가지는 개발 시간이 될 수 있었던 것 같다.