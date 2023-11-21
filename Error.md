## 강의를 수강하며 만난 모든 에러를 정리합니다 😣

### 1. java version issue
자바 11버전 사용 시, pom.xml에 의존성 추가가 필요하다.

    <dependency>
        <groupId>javax.xml.bind</groupId>
         <artifactId>jaxb-api</artifactId>
        <version>2.3.0</version>
     </dependency>

출처: https://www.inflearn.com/questions/13985/java11-javax-xml-bind-jaxbexception-%EC%97%90%EB%9F%AC