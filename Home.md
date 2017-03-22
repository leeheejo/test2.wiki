# Spring + MyBatis + MySQL 연동
### Spring, MyBatis 의 기본 정의 및 프로젝트 환경 설정 시 유의 사항

Spring
정의
자바 엔터프라이즈 개발을 편하게 해주는 오픈소스 경량급 애플리케이션 프레임워크.
IOC (Inversion of Control)
인스턴스의 생성부터 소멸까지의 객체의 생명주기 관리를 개발자 대신 스프링이 대신 해줌. 
프로젝트의 규모가 커질 때 많은 객체를 관리하지 않아도 되는 이점. 
DI(Dependency Injection)
각 계층 사이, 각 클래스 사이에 필요로 하는 의존 관계를 컨테이너가 자동으로 연결. 
ex)  
`@Repository(value="User")`
`public interface UserDao {`
	`public void insertUser(HashMap<String, Object> map);`
`}`
`@Repository`
`public class UserDaoImpl implements UserDao {`
	`@Override`
	`public void insertUser(HashMap<String, Object> map) {`
		`// TODO Auto-generated method stub`
		`sqlSession.insert(PATH + "insertUser", map);`
	`}`
`}`
`@Service`
`public class UserServiceImpl implements UserService{`
	`@Autowired`
	`private UserDao userDao;`
	`@Override`
	`public void insertUser(HashMap<String, Object> map) {`
		`// TODO Auto-generated method stub`
		`userDao.insertUser(map); `
		
	`}`
`} `
※UserServiceImpl에서 UserDao의 insertUser()메소드를 호출하면 UserDaoImpl에 선언된 insertUser()메소드의 내용이 실행됨. 
주요 요소
DAO
Serive에 의해 호출되어 쿼리를 담당하는 SqlClientTemplete 객체를 Spring으로부터 주입받아 SqlMapClientTemplet 객체에 쿼리 수행을 위임하고 처리결과를 Service에 반환. 
Service
Controller에 의해 호출되어 실제 비즈니스 로직과 트랜잭션을 처리. DAO객체를 Spring으로부터 주입 받아 DB처리하고 처리결과를 Controller에 반환.
Controller
사용자에 의해 호출되어 사용자의 request를 전달 받고 해당 요청의 비즈니스 처리를 담당하는 서비스 객체를 Spring으로부터 주입 받아 그 서비스 객체에 처리 위임. 처리 결과와 결과화면을 Dispatch Servlet으로 반환 
Mapper 
비즈니스 도메인 별 실제 쿼리 저장 (※각 id와 DAO 메소드명이 같아야함.)

Spring MVC
 
1.	프론트 컨트롤러 Dispatch Servlet는 모든 요청을 가로챔
2.	Dispatch Servlet 는 xml 파일에서 매핑된 핸들러들의 정보 얻음
3.	요청을 Controller로 포워드
4.	Dispatcher Servlet은 xml파일에서 Controller 에서 처리된 결과를 보여줄 View를 결정하는 View Resolver를 체크
5.	특정 View 컴포넌트를 호출
MyBatis
정의
	객체지향 언어인 자바의 관계형 데이터 베이스 프로그래밍을 좀 더 쉽게 할 수 있도록 도와주는 개발 프레임 워크. 
	개발자가 지정한 SQL, 저장프로시저 그리고 몇가지 고급 매핑을 지원하는 퍼시스턴스 프레임워크.
	기존의 JDBC를 이용하여 프로그래밍하는 방식은 프로그램 소스 안에 SQL문을 작성하였지만, MyBatis를 이용하면 SQL문을 프로그램에서 분리하여 XML 파일에 별도로 작성.

















개발환경 구축
다운로드 필요
STS, JDK, Apache Tomcat, MySQL
1.	Spring Tool Suite (3.8.3.RELEASE for Windows)  
https://spring.io/tools/sts
2.	JDK 1.8 
http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
3.	Apache Tomcat 8.5
https://tomcat.apache.org/download-80.cgi
4.	MySQL Installer MSI (MySQL Server, Workbench 등등 full package 다운)
 https://dev.mysql.com/downloads/mysql/ 

STS 환경설정
톰캣 설정하기
Window > Prefrences > Server > Runtime Environments > Add…
에서 자신이 다운 받은 Apache Tomcat에 맞게 Tomcat 설정. 
프로젝트 생성
File > New > Sprig Legacy Progect > Spring MVC Project 로 프로젝트 생성 
maven에 dependency 설정
pom.xml (의존 라이브러리 관리 xml)  dependencies 안에 아래 추가 
		<!-- db 연결 관련 -->
		<!-- spring-jdbc -->
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-jdbc</artifactId>
			<version>${org.springframework-version}</version>
		</dependency>
		<!-- mysql-connector-java -->
		<dependency>
			<groupId>mysql</groupId>
			<artifactId>mysql-connector-java</artifactId>
			<version>5.1.38</version>
		</dependency>
		<!-- MyBatis 관련 -->
		<dependency>
			<groupId>org.mybatis</groupId>
			<artifactId>mybatis</artifactId>
			<version>3.3.1</version>
		</dependency>
		<dependency>
			<groupId>org.mybatis</groupId>
			<artifactId>mybatis-spring</artifactId>
			<version>1.2.5</version>
		</dependency>
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-test</artifactId>
			<version>${org.springframework-version}</version>
		</dependency>


root-context.xml 에 mysql 연동 정보, mapper 정보 추가 
root-context.xml beans 안에 아래 추가 

<!-- Root Context: defines shared resources visible to all other web components -->
	<bean id=" "
		class="org.springframework.jdbc.datasource.DriverManagerDataSource">
		<property name="driverClassName" value="com.mysql.jdbc.Driver"></property>
		<property name="url" value="jdbc:mysql://127.0.0.1:3306/icontrols"></property> 

※ value="jdbc:mysql://127.0.0.1:3306/(자신이 사용할 스키마명)"

		<property name="username" value="root"></property>
		<property name="password" value="mysql"></property>
	</bean>


※ value들 mysql에서 자신이 사용하는 username과 password

	<bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
		<property name="dataSource" ref="dataSource" />
		<property name="mapperLocations"
			value="classpath:mapper/**/*.xml" />
	</bean>

※	여기서 사용한 mapper value를 제대로 안쓰면 에러(주의)

	<bean id="sqlSession" class="org.mybatis.spring.SqlSessionTemplate">
		<constructor-arg ref="sqlSessionFactory"></constructor-arg>
	</bean>

