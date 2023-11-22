#  강의를 수강하며 만난 모든 에러를 정리합니다 😣

## 환경설정(pom.xml)
### 1. java version issue
자바 11버전 사용 시, pom.xml에 의존성 추가가 필요하다.

    <dependency>
        <groupId>javax.xml.bind</groupId>
         <artifactId>jaxb-api</artifactId>
        <version>2.3.0</version>
     </dependency>

**Reference**
* https://www.inflearn.com/questions/13985/java11-javax-xml-bind-jaxbexception-%EC%97%90%EB%9F%AC

***

### 2. lombok 추가
스프링부트 2.x.x 버전 + 자바 11 + application.yml에 너무 익숙해져서 pom.xml에 의존성을 추가하는 것에서도 에러가 펑펑 터진다!<br>
강의 중에, @Getter, @Setter 어노테이션 대신 직접 코드로 작성하는 부분이 있어서 의존성을 추가하고 어노테이션으로 대체하려 했지만 아래와 같은 에러가 나왔다.


    //❌에러 내용
    Could not find artifact org.projectlombok:lombok:pom:unknown in central (https://repo.maven.apache.org/maven2)
    Could not find artifact org.projectlombok:lombok:pom:unknown in central (https://repo.maven.apache.org/maven2)

<br>

    <!-- 의존성 추가 -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.6</version>
        <optional>true</optional>
    </dependency>

<br>

    <!-- 플러그인 추가 -->
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <configuration>
                    <excludes>
                            <exclude>
                                <groupId>org.projectlombok</groupId>
                                <artifactId>lombok</artifactId>
                            </exclude>
                    </excludes>
                </configuration>
            </plugin>
        </plugins>
    </build>
<br>

또한, `<dependency>` 하단 `<version>`을 작성하지 않으면 에러가 뜬다. 적절한 버전을 추가해주어야 정상적으로 작동한다.

**Reference**
* https://baekh-93.tistory.com/59
* https://velog.io/@kyumin__/Spring-%EC%8A%A4%ED%94%84%EB%A7%81-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EC%97%90-lombok-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC-%EC%B6%94%EA%B0%80%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0

***

### 3. Intellij에 h2데이터베이스 연결하기

🤔 properties파일에 database경로를 추가하는 것도 안되고, pom.xml에서 잘 되지 않아서 intellij의 데이터베이스에 로컬 h2를 연결해서 사용하려고 했다.<br>
하지만 `Database may be already in use: null.`에러가 발생했다.<br>
문제 원인은 Connection type을 설정해주지 않은 것, 데이터베이스 path를 올바르게 설정하지 않은 것이었다. 아래와 같이 설정하지 쉽게 해결되었다.

    jdbc:h2:tcp://localhost/~/jpa-test


![image](https://github.com/kokojihye/INFLEARN__jpa-begin/assets/95533614/f9f6e407-3515-436a-b330-9ba6f5bc8fd7)

**Reference**
* https://www.inflearn.com/questions/211951/database-may-be-already-in-use-null-%EC%97%90%EB%9F%AC-%EB%B0%9C%EC%83%9D-%E3%85%A0%E3%85%A0