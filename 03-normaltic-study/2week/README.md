# 2week
2주차 과제 및 공부 내용

## 개인 공부
### URL
> Uniform Resource Locator : 규격의 자원 위치지정자

네트워크 상에서 자원이 어디 있는지 알려주기 위한 규약이다.<br>
즉, 컴퓨터 네크워크에서의 위치를 지정하는, 리소스에 대한 참조 및 검색 메커니즘이다.

URL은 웹사이트 주소뿐만 아니라 컴퓨터 네트워크상의 자원을 모두 나타낼 수 있다.

주소에 맞는 프로토콜울 알아야하며 그에 맞는 프로토콜로 접속해야한다.

### Hosts.txt
> 호스트(서버)의 숫자 주소 대신 더 단순하고 쉬운 이름을 사용하는 방법으로 매핑한 파일

호스트들의 숫자 주소와 호스트의 이름을 매핑한 `HOSTS.TXT`파일을 의미한다.<br>
모든 사람의 접근을 위해서 현재는 DNS 서버를 통해 사용되고 있어 파일을 직접 만들지 않아도 사용이 가능하다.

![리눅스 hosts](./img/1-hosts_file.png)

현재에서도 사용되고 있으며, DNS 질의 순서는 다음과 같다.
1. Local 환경 쿼리
2. 내부 네트워크 쿼리
3. 외부 공인 DNS 쿼리

### DNS (주소)
> Domain Name System

각 주소는 IP주소이지만 모두가 IP를 외우고 다닐 수 없기 때문에 쉽게 기억 할 수 있는 도메인 주소 체계이다.<br>
도메인이름의 수직적인 체계를 말한다.

도메인 서버 계층
- root DNS
- 책임 DNS
- 로컬 DNS

도메인의 계층 구조는 오른쪽부터 왼쪽으로 내려간다.
- 루트 DNS
    - 가장 상위에 있는 DNS이다.
    - `.com`, `.kr` 등이 해당한다.
- 책임 DNS
    - `naver`, `google`등이 해당한다.
    - 루트 DNS의 서브 도메인이다.
- 로컬 DNS
    - `www`등이 해당한다.

각 레이블은 최대 63개의 문자를 사용할 수 있고, 전체 도메인 이름은 253개 문자를 초과할 수 없다.

### Protocol
> 통신 프로토콜 또는 통신 규약은 컴퓨터나 원거리 통신 장비 사이에서 메세지를 주고 받는 양식과 규칙의 체계이다.
> 즉 통신 규약 및 약속이다.

해당 파트에서는 응용 계층에서의 프로토콜만 다룬다.

예를 들어 `http://www.test.com`이라는 주소가 있다고 가정할 때
- `http`이 프로토콜을 의미한다.
- 서버가 기본 포트를 사용한다면 포트번호를 생략 가능해진다.

#### HTTP
> HyperText Transfer Protocol : 하이퍼 본문 전송 규약

`WWW`(World Wide Web)상에서 정보를 주고 받을 수 있는 통신 프로토콜이다.<br>
주로 `HTML`문서를 전송하는 용도에 쓰인다.

`TCP`를 사용하고 `HTTP/3`부터는 `UDP` 및 80번 포트를 사용한다.<br>
1999년 1.1dl 발표되었다.

클라이언트와 서버 사이에 이루어지는 상호 대화를 위한 요청-응답 프로토콜이다.

##### 메세지 포맷
클라이언트와 서버 사이의 소통은 평문 메세지로 이루어진다.<br>
클라이언트는 서버로 요청을 전달하며 서버는 응답 메세지를 보낸다.

**요청 메세지**
- 요청 내용 : `GET /board/logo.jpg HTTP/1.1`
    - GET메소드 사용을 의미한다.
    - `board/logo.jpg` 파일의 위치을 의미한다.
    - 통신 프로토콜과 버전을 의미한다.
- 헤더 : `Accept-language: en`
    - 쿠키나 기타 정보들을 의미한다.
- 빈줄 (empty line)
- 바디 : 추가적인 메세지
    - `POST`메소드등에서 서버로 전달할 추가적인 매개변수들을 의미한다.

**메서드**
흔히 사용되는 4가지만 서술한다.
- POST
    - 로그인이나, 회원가입등 서버에 변수를 전달하여 저장하는 목적으로 자주 사용된다.
    - 요청에 바디가 존재한다.
- GET
    - 게시글 정보 조회, 마이페이지등 서버에 저장된 값을 가져오는 목적으로 사용된다.
    - 요청에 바디는 선택사항이다.
- PUT
    - 내 정보 수정등 서버에 저장된 리소스 모든 것을 업데이트하는 목적으로 사용된다.
    - 요청에 바디가 존재한다.
- DELETE
    - 게시글 삭제등 서버에 저장된 리소스를 삭제하는 목적으로 사용된다.
    - 요청에 바디는 선택사항이다.

**응답 메세지**
- 상태표시 행 : `HTTP/1.1 200 OK`
- 응답 헤더필드 : `Content-Type: text/html`
- 빈줄
- 바디

##### 응답 코드
- 100번대 `Informational`
    - 정보 교환 관련 응답에 사용되는 코드이다.
- 200번대 `Success`
    - 데이터 전송이 성공적으로 이루어졌거나, 이해되었거나, 수락되었음을 알리는 응답 코드이다.
- 300번대 `Redirection`
    - 자료의 위치가 바뀌었음을 알리는 응답코드이다.
- 400번대 `Client Error`
    - 사용자측의 잘못된 입력이나, 요청을 알리는 응답코드이다.
- 500번대 `Server Error`
    - 서버측의 오류로 올바른 요청을 처리할 수 없음을 알리는 응답코드이다.
    - 서버의 정보를 전달하는 문제가 발생할 수 있어 `exception`(예외처리)를 해주는 것이 좋다.

#### HTTPS
> HyperText Transfer Protocol Secure : 하이퍼 본문 전송 규약 보안

HTTP는 평문으로 데이터를 주고 받기 때문에 취약하기 때문에 안전한 통신을 위해 암호화를 사용하여 하는 프로토콜이다.

`TLS`또는 `SSL`을 사용하여 암호화된다.<br>

**HTTP over TLS** 또는 **HTTP over SSL**이라고도 불린다.

##### HTTP와의 차이점
포트
- HTTP : 80
- HTTPS : 443

또한 HTTP는 암호화 되지 않아 중간자 공격 및 스누핑(Snooping)에 취약하다.

## homework
src 내부 파일은 총 2가지로 index.html, login_proc.php가 존재한다.<br>
index.html만 완성되어 있고, login_proc.php를 완성하는 것이 목적으로 DB사용의 경험을 익히는 단계로 생각된다.

![DB](./img/2-db.png)

DB에서 사용되는 스키마 목록을 확인하고 testWeb을 사용한다.<br>
`use testWeb;` 실행 후 `show tables;`를 통해 테이블들을 확인<br>
`userMember`테이블 확인했다.
```bash
MariaDB [testWeb]> select * from userMember;
+-----------+----------+-----------+-----------------+
| userId    | userPass | userName  | userEmail       |
+-----------+----------+-----------+-----------------+
| doldol    | 2947382  | 돌돌      | dol@test.com    |
| dongdong  | 13561356 | 동동      | dong@test.com   |
| normaltic | 1234     | 노말틱    | normal@test.com |
+-----------+----------+-----------+-----------------+
3 rows in set (0.001 sec)
```
계정 정보 확인 완료했으므로 `login_proc.php`를 작성 진행
```php
<?php
    // (1) 숙제 서버의 DB를 확인해보세요! 
    // docker exec -it homework4 mysql -uroot -p12341234
    $host = "localhost";
    $user = "root";
    $password = "12341234";
    $db = "testWeb";

    $conn = mysqli_connect($host, $user, $password, $db);

    $id = $_POST['id'];
    $pw = $_POST['pw'];

    $sql = "SELECT userId, userPass FROM userMember WHERE userId = '$id';";
    $result = mysqli_query($conn, $sql);
    // (2) 로그인 성공! 실패를 직접 작성해보세요!
    if ($row = mysqli_fetch_array($result)) {
        if ($row['userPass'] == $pw) {
            echo "로그인 성공!";
        } else {
            echo "아이디 혹은 비밀번호가 잘못되었습니다.";
        }
    } else {
        echo "아이디 혹은 비밀번호가 잘못되었습니다.";
    }
?>
```
아이디가 미존재하는 것과 비밀번호 틀린것을 같이 묶은 이유는<br>
무엇이 틀린지 정보를 주지 않는 것이 좋을 것으로 판단하여 동일하게 지정했다.

## homework2
src 내부 파일은 총 6가지로 index.html, login_proc.php, join_proc.php, join.html, main.php, mypage.php가 존재한다.<br>
완성된 것은 없고, 회원가입, 로그인, 마이페이지화면등을  완성하는 것이 목적이다.<br>
DB사용의 경험을 익히는 단계로 생각된다.

### DB 확인
DB에 대한 정보가 있는지부터 확인을 진행했다.
```bash
MariaDB [(none)]> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.001 sec)
```
#### 스키마 생성
별도로 데이터베이스(스키마)가 존재하지 않으므로 다음과 같이 생성한다.
```bash
MariaDB [(none)]> create database homework;
Query OK, 1 row affected (0.001 sec)
```
참고로 `create schema {database_name};`도 가능하다.

#### 테이블 생성
먼저 `use homework;`를 사용해 스키마로 들어간다.
```bash
MariaDB [homework]> create table member(
    -> loginId varchar(50) not Null primary key,
    -> password varchar(100) not null,
    -> name varchar(30) not null,
    -> email varchar(50) not null
    -> );
```
member라는 이름의 테이블을 생성하고, 각 컬럼은 아이디, 이름, 이메일, 비밀번호 총 4가지로 구성했다.<br>
따로 정해진 내용은 없어서, 모든 내용의 not null을 추가하고, primary key로 로그인 ID로 지정했다.
```bash
MariaDB [homework]> show columns from  member;
+----------+--------------+------+-----+---------+-------+
| Field    | Type         | Null | Key | Default | Extra |
+----------+--------------+------+-----+---------+-------+
| loginId  | varchar(50)  | NO   | PRI | NULL    |       |
| password | varchar(100) | NO   |     | NULL    |       |
| name     | varchar(30)  | NO   |     | NULL    |       |
| email    | varchar(50)  | NO   |     | NULL    |       |
+----------+--------------+------+-----+---------+-------+
4 rows in set (0.002 sec)
```
잘 만들어졌는지 확인하기 위해 `show columns`를 활용해 확인했다.

#### index.html
가장 처음 보여질 화면으로 로그인 화면을 생성해봤다.
```html
<html>
    <h1>로그인 페이지</h1>
    <form action="login_proc.php" method="POST">
        <table>            
            <tr>
                <th>아이디</th>
                <td>:</td>
                <td><input type="text" name="id"></td>
            </tr>
            <tr>
                <th>비밀번호</th>
                <td>:</td>
                <td><input type="password" name="pw"></td>
            </tr>
        </table>
        <input type="button" value="로그인">
        <button formaction="./join.html">회원가입</button>
    </form>
</html>
```
![index.html](./img/4-index.png)

button과 input의 차이점은 확장성의 차이를 가진다.
- input은 스스로 닫는 태그이기 때문에 하위 태그를 추가 할 수 없다.
- button은 스스로 닫지 않는 태그이기 때문에 하위 태그를 추가 할 수 있다.

따라서 디자인적인 요소추가가 필요하다면 button을 사용하는 것이 좋다.

#### join.html
회원이 없어 로그인이 불가능 하기에 회원가입 화면 먼저 구현 진행한다.
```html
<html>
    <h1>회원 가입 페이지</h1>
    <form action="join_proc.php" method="POST">
        <table>        
            <tr>
                <th>아이디</th>
                <td>:</td>
                <td><input type="text" name="id"></td>
            </tr>
            <tr>
                <th>비밀번호</th>
                <td>:</td>
                <td><input type="password" name="pw"></td>
            </tr>
            <tr>
                <th>이름</th>
                <td>:</td>
                <td><input type="text" name="name"></td>
            </tr>
            <tr>
                <th>이메일</th>
                <td>:</td>
                <td><input type="email" name="email"></td>
            </tr>
        </table>
        <button type="submit">회원가입 진행</button>
    </form>
</html>
```
![join.html](./img/5-join.png)

`join_proc.php`에 요청이 잘가는지 확인 진행
![join_check](./img/6-join_check.png)
![join_check2](./img/7-join_check2.png)

입력한 값이 원하는 곳에 전송됨을 확인했다.

#### join_proc.php
회원가입 로직을 작성하게 되는데 다음과 같은 유의사항이 필요하다.
1. 모든 값이 존재 해야한다.
2. primary key가 존재해 ID가 중복되지 않은지 확인 해야한다.
3. 실패한다면 실패 메세지와 이전화면으로 보낸다.
4. 성공한다면 성공 메세지와 로그인 화면으로 보낸다.
```php
<?php
    $host = 'localhost';
    $dbUser = 'root';
    $dbPassword = '12341234';
    $db = 'homework';

    $conn = mysqli_connect($host, $dbUser, $dbPassword, $db);

    $id = $_POST['id'];
    $pw = $_POST['pw'];
    $name = $_POST['name'];
    $email = $_POST['email'];

    print_r($id);

    $find_sql = "select * from member where loginId = '$id';";
    $find_result = mysqli_query($conn, $find_sql);

    if($row = mysqli_fetch_array($find_result)){
        echo "<script>alert('중복된 아이디입니다.'); location.href = './join.html';</script>";
    } else {
        $insert_sql = "insert into member values('$id','$pw','$name', '$email')";
        $insert_result = mysqli_query($conn, $insert_sql);
        if ($insert_result === false){
            echo "<script>alert('서버 오류로 처리하지 못했습니다.\\n다시 진행해주세요.'); location.href = './join.html';</script>";
        } else {
            echo "<script>alert('회원가입 성공!'); location.href = './index.html';</script>";
        }
    }
?>
```
![success](./img/8-success_join.png)
![inserted](./img/9-inserted.png)
![failed](./img/10-failed.png)

성공 확인과 중복 가입 방지를 완성했다.

#### login_proc.php
로그인 로직을 생성
```php
<?php
    session_start();

    $host = 'localhost';
    $dbUser = 'root';
    $dbPassword = '12341234';
    $db = 'homework';

    $conn = mysqli_connect($host, $dbUser, $dbPassword, $db);

    $id = $_POST['id'];
    $pw = $_POST['pw'];

    $sql = "select * from member where loginId = '$id'";
    $result = mysqli_query($conn, $sql);

    if($row = mysqli_fetch_array($result)){
        if($row['password'] == $pw){
            $_SESSION['id'] = $id; 
            header("Location: main.php");
        } else {
            echo "<script>alert('잘못된 아이디 혹은 비밀번호입니다.\\n다시 시도 해주세요.'); location.href = './index.html';</script>";
        }
    } else {
        echo "<script>alert('잘못된 아이디 혹은 비밀번호입니다.\\n다시 시도 해주세요.'); location.href = './index.html';</script>";
    }
?>
```
어떻게하면 로그인을 하지 비인가자(로그인 하지 않은 사람)가 접근 못하게 할 수 있을까 고민을 했다.<br>
쿠키도 방법으로 생각되지만 스터디에선 session을 사용하였기에 세션으로 진행했다.

추가로 `alert`이 실행되지 않은 문제를 발견했다.<br>
원인을 찾기 위해 `HTTP history`를 확인했다.
![response](./img/11-response.png)

`\n`이 문자열로 인식이 안되고 다음줄로 바꿔버린거다.<br>
문자열 리터럴을 확인했다.<br>

우선적으로 `php`가 먼저 처리를 진행하고 `js`가 처리하는 순으로 진행된다.
1. php의 ""
    - `echo "Hello world!\nasd";` 결과는 다음과 같다.
    ```bash
    Hello world!
    asd
    ```
2. php의 ''
    - `echo 'Hello world!\nasd';`
    ```bash
    Hello world!\nasd
    ```

따라서 php가 우선적으로 `\n`에 대해서 변환을 진행했기 때문에 js문법이 깨진것으로 판단된다.<br>
`\\n`으로 변경해 정상 작동을 확인했다.
![failed](./img/12-failed.png)

#### main.png
메인 페이지에서는 저장된 session값을 가지고 sql조회를 진행하고,<br>
비인가자의 접근을 막는 방법으로 구성했다.
```php
<?php
    session_start();

    $host = 'localhost';
    $dbUser = 'root';
    $dbPassword = '12341234';
    $db = 'homework';

    $conn = mysqli_connect($host, $dbUser, $dbPassword, $db);

    if(!isset($_SESSION['id'])){
        header("Location: index.html");
        exit;
    }

    $id = $_SESSION['id'];

    $sql = "select * from member where loginId = '$id'";
    $result = mysqli_query($conn, $sql);
    $row = mysqli_fetch_array($result);
?>
<html>
    <h1>메인 페이지</h1>
    <form>
        <b><?php echo $row['name']; ?></b>님 환영합니다.<br>
        <button formaction="./mypage.php">마이페이지</button>
    </form>
</html>
```
![success_login](./img/13-success_login.png)

#### mypage.php
마이페이지 또한 저장된 session값을 가지고 sql조회를 진행하고,<br>
비인가자의 접근을 막는 방법으로 구성했다.
```php
<?php
    session_start();

    $host = 'localhost';
    $dbUser = 'root';
    $dbPassword = '12341234';
    $db = 'homework';

    $conn = mysqli_connect($host, $dbUser, $dbPassword, $db);

    if(!isset($_SESSION['id'])){
        header("Location: index.html");
        exit;
    }

    $id = $_SESSION['id'];

    $sql = "select * from member where loginId = '$id'";
    $result = mysqli_query($conn, $sql);
    $row = mysqli_fetch_array($result);
?>
<html>
    <h1>마이 페이지</h1>
    <form action="main.php" method="GET">
        <table>        
            <tr>
                <th>아이디</th>
                <td>:</td>
                <th><?php echo $row['loginId'] ?></th>
            </tr>
            <tr>
                <th>이름</th>
                <td>:</td>
                <th><?php echo $row['name'] ?></th>
            </tr>
            <tr>
                <th>이메일</th>
                <td>:</td>
                <th><?php echo $row['email'] ?></th>
            </tr>
        </table>
        <button type="submit">메인으로</button>
    </form>
</html>
```
![mypage](./img/14-mypage.png)

## 마무리
이번주 내용도 재밌었습니다.<br>
지금으로써 개선 해야할 부분으로 하드코딩된 DB 정보나 sqli의 취약해보이는 쿼리문등 있지만<br>
추가적으로 추후에 배울것으로 이해해서 따로 적용은 하지 않고 이번주 내용만 집중적으로 다뤄서 작업해봤습니다.<br>
ai 활용해서 꾸미는 건 추후 공개하겠습니다.