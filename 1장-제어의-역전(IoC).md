# 오브젝트 팩토리 
## 테스트 코드의 관심사 분리하기
* 지금까지의 리펙토링은 책임이나 관심사를 분리하는 것이였으므로 테스트 코드도 책임과 관심사를 분리하자
* 분리시킬 기능을 담당할 클래스를 만들어 객체의 생성방법을 결정하고 만들어진 오브젝트를 돌려주도록 분리하자 (이런기능을 팩토리라고 부른다. 디자인패턴의 팩토리 메소드패턴이나 추상 팩토리 패턴 과는 다르다)

```java
public class DaoFactory {
	public UserDao userDao(){
		ConnectionMaker connectionMaker = new DConnectionMaker();
		UserDao userDao = new UserDao(connectionMaker);
		
		return userDao;
	}
}
```

```java
public class AppMain {
	public static void main(String[] args) throws ClassNotFoundException, SQLException {
		UserDao userDao = new DaoFactory().userDao();
		
		User user = new User();
		user.setId("clghks");
		user.setName("최치환");
		user.setPassword("married");
		
		userDao.add(user);
		
		System.out.println(user.getId() + " 등록 성공");
		
		User user2 = userDao.get(user.getId());
		System.out.println(user2.getName());
	}
}
```

## 오브젝트 팩토리의 활용
* DaoFactory에 UserDao가 아닌 다른 DAO의 생성 기능을 넣으면 ConnectionMaker 구현클래스를 생성 부분에 코드가 중복된다.
```java
public class DaoFactory {
	public UserDao userDao(){
		ConnectionMaker connectionMaker = new DConnectionMaker();
		UserDao userDao = new UserDao(connectionMaker);
		
		return userDao;
	}
	
	public AccountDao accountDao(){
		ConnectionMaker connectionMaker = new DConnectionMaker();
		AccountDao accountDao = new AccountDao(connectionMaker);
		
		return accountDao;
	}
	
	public MessageDao messageDao(){
		ConnectionMaker connectionMaker = new DConnectionMaker();
		MessageDao messageDao = new MessageDao(connectionMaker);
		
		return messageDao;
	}
}
```

* 중복문제를 해결하기 위해서 ConnectionMaker의 구현 클래스를 결정하고 오브젝트를 만드는 코드를 별도의 메소드로 뽑아내자
```java
public class DaoFactory {
	public UserDao userDao(){
		UserDao userDao = new UserDao(connectionMaker());		
		return userDao;
	}
	
	public AccountDao accountDao(){
		AccountDao accountDao = new AccountDao(connectionMaker());		
		return accountDao;
	}
	
	public MessageDao messageDao(){
		MessageDao messageDao = new MessageDao(connectionMaker());		
		return messageDao;
	}
	
	public ConnectionMaker connectionMaker(){
		return new DConnectionMaker();
	}
}
```

# 제어권의 이전을 통한 제어관계 역전 
## 제어의 역전이란 프로그램의 제어흐름 구조가 뒤바뀌는 것이라고 설명할 수 있다. 

* **초기 초난감 DAO**
	* 초기 초난감 DAO에서는 main() 메소드에서 UserDao 클래스의 오브젝트를 직접 생성하고, 만들어진 오브젝트의 메소드를 사용한다.
	* UserDao 또한 자신이 사용할 ConnectionMaker의 구현 클래스를 자신이 결정하고 오브젝트를 필요한 시점에 생성하고 사용한다.
	* 모든 오브젝트가 능동적으로 자신이 사용할 클래스를 결정하고, 언재 어떻게 오브젝트를 만들지 스스로 관장한다. 
* **제어의 역전**
	* 오브젝트가 자신이 사용할 오브젝트를 스스로 선택하지 않는다. 당연히 생성도 안함.
	* 자신도 어떻게 만들어지고 어디서 사용되는지를 알 수 없다. 
	* 모든 제어 권한을 자신이 아닌 다른 대상에게 위임하기 때문이다.
	* main()과 같은 엔트리 포인트를 제외하면 모든 오브젝트는 위임받은 제어권한을 같는 특별한 오브젝트에 의해 결정되고 만들어진다.

## 프레임워크와 라이브러리

* **프레임워크**
	* 미리 만들어둔 반제품이나, 확장해서 사용할 수 있도록 준비된 추상 라이브러리의 집합이 아니다.
	* 어플리케이션 코드가 프레임워크에 사용된다. (보통 프레임워크 위에 개발한 클래스를 등록해두고, 프레임워크가 흐름을 주도하는 중에 개발자가 만든 애플리케이션 코드를 사용하는 방식)
	* 프레임워크에는 분명한 제어의 역전 개념이 적용되어 있어야한다. 
* **라이브러리**
	* 라이브러리를 사용하는 애플리케이션 코드는 애플리케이션 흐름을 직접 제어한다.
	* 동작중에 필요한 기능이 있을 때 능동적으로 라이브러리를 사용한다. 

# 스프링의 IoC
## 오브젝트 펙토리를 이용한 스프링 IoC
* 스프링이 제어권을 가지고 직접 만들고 관계를 부여하는 오브젝트를 빈(Bean)이라고 한다.
* 빈(Bean)의 생성과 관계설정 같은 제어를 담당하는 IoC 오브젝트를 빈(Bean) 팩토리라고 한다. 

## UserDao의 DaoFactory를 스프링에서 사용이 가능하도록 변경 해보자
* 스프링이 빈 팩토리를 위한 오브젝트 설정을 담당하는 클래스라고 인식할수 있도록 @Configuration 애노테이션을 붙여준다.
* 오브젝트를 만들어주는 메소드에는 @Bean이라는 애노테이션을 붙여준다.
* DaoFactory를 설정정보로 사용하는 애플리케이션 컨텍스트를 만들어보자
* ApplciationContext를 구현한 클래스 중에 @Configuration 애노테이션이 붙은 설정정보를 사용하려면 AnnotationConfigApplcationContext를 사용한다. 

```java
@Configuration
public class DaoFactory {
	@Bean
	public UserDao userDao(){
		UserDao userDao = new UserDao(connectionMaker());		
		return userDao;
	}

	@Bean
	public ConnectionMaker connectionMaker(){
		return new DConnectionMaker();
	}
}
```

```java
public class AppMain {
	public static void main(String[] args) throws ClassNotFoundException, SQLException {
		ApplicationContext context = new AnnotationConfigApplicationContext(DaoFactory.class);
		UserDao userDao = context.getBean("userDao", UserDao.class);
		
		User user = new User();
		user.setId("clghks");
		user.setName("최치환");
		user.setPassword("married");
		
		userDao.add(user);
		
		System.out.println(user.getId() + " 등록 성공");
		
		User user2 = userDao.get(user.getId());
		System.out.println(user2.getName());
	}
}
```
## UserDao의 DaoFactory를 애플리케이션 컨텍스트를 적용했을때 얻을 수 있는 장점
* 클라이언트는 구제척인 팩토리 클래스를 알 필요가 없다.
	* DaoFactory 처럼 IoC를 적용한 오브젝트가 추가 되더라도 팩토리 오브젝트를 생성할 필요가 없다.
	* 오브젝트 팩토리가 아무리 많아져도 이를 알아야 하거나 직접 사용할 필요가 없다.  
* 애플리케이션 컨텍스트는 종합 IoC 서비스를 제공해준다.
	* 오브젝트 생성, 관계설정, 오브젝트가 만들어지는 방식, 시점과 전략을 다르게 가져갈 수 있다. 
	* 자동생성, 오브젝트에 대한 후처리, 정보의 조합, 설정 방식의 다변화, 인터셉팅 등 다양한 기능을 제공한다. 
* 애플리케이션 컨텍스트는 빈을 검색하는 다양한 방법을 제공한다. 
	* 빈의 이름을 이용해서 찾아주거나 타입만으로 검색할 수 있다.
 	* 특별한 애노테이션이 설정 되어 있는 빈을 찾을 수 도 있다. 

## 스프링 IoC 용어 정리 
* 빈(Bean)
	* 빈 또는 빈 오브젝트는 스프링이 IoC 방식으로 관리하는 오브젝트라는 뜻이다. 
	* 스프링이 직접 생성과 제어를 담당하는 오브젝트만을 빈이라고 부른다.
* 빈 팩토리(Bean Factory)
	* IoC를 담당하는 핵심 컨테이너를 가르킨다.
	* 빈을 등록하고, 생성하고, 조회하고 돌려주고, 그외 부가적인 빈을 관리하는 기능을 담당한다. 
* 애플리케이션 컨텍스트(Application Context)
	* 빈 팩토리를 확장한 IoC 컨테이너다.
	* 빈 팩토리라고 부를 때는 주로 빈의 생성과 제어의 관점에서 이야기하는 것이고, 애플리케이션 컨텍스트라고 할 때는 스프링이 제공하는 애플리케이션 지원 기능을 모두 포함해서 이야기하는 것 
* 설정정보/설정 메타정보(Configuration metadata)
	* IoC 컨테이너에 의해 관리되는 애플리케이션 오브젝트를 생성하고 구성할때 사용된다.
* 컨테이너 또는 IoC 컨테이너
	* 애플리케이션 컨텍스트나 빈 팩토리를 컨테이너 또는 IoC 컨테이너라고 하기도 한다.
* 스프링 프레임워크 
	* IoC 컨테이너, 애플리케이션 컨텍스트를 포함해서 스프링이 제공하는 모든 기능을 통틀어 말할때 사용한다. 

# 싱글톤 레지스트리와 오브젝트 스코프 
* DaoFactory를 직접 사용하는 것과 애플리케이션 컨텍스트를 통해 사용하는 것은 테스트 결과만 보면 동일하지만, 오브젝트 생성에 차이가 있다.
	* 애플리케이션 컨텍스트는 싱글톤으로 저장하고 관리한다. (싱글톤 레지스트리)

## userDao() 메소드를 두 번 호출해서 리턴되는 UserDao 오브젝트를 비교해보자.
### DaoFactory를 직접 사용할 때
```java
public class SingletonMain {
	public static void main(String[] args) {
		DaoFactory daoFactory = new DaoFactory();
		
		UserDao userDao = daoFactory.userDao();
		UserDao userDao1 = daoFactory.userDao();

		System.out.println(userDao);
		System.out.println(userDao1);
	}
}
```
![alt text](https://github.com/clghks/javacafe_spring/blob/master/WikImage/image3.png "이미지3")

### 애플리케이션 컨텍스트를 사용할 때
```java
public class SingletonMain {
	public static void main(String[] args) {
		ApplicationContext context = new AnnotationConfigApplicationContext(DaoFactory.class);
		UserDao userDao = context.getBean("userDao", UserDao.class);
		UserDao userDao1 = context.getBean("userDao", UserDao.class);

		System.out.println(userDao);
		System.out.println(userDao1);
	}
}
```
![alt text](https://github.com/clghks/javacafe_spring/blob/master/WikImage/image4.png "이미지4")

## 서버 애플리케이션과 싱글톤 
* 스프링이 처음 설계됐던 대규모의 엔터프라이즈 서버환경은 많은 요청을 처리해야하는 높은 성능이 요구되는 환경이었다.
* 매번 클라이언트의 요청에 따라 각 로직을 담당하는 오브젝트를 새로 만들어 사용할 경우 많은 요청이 오게되면 서버가 감당하기 힘들어진다.
* 서블릿 또한 하나의 오브젝트만 만들어 놓고 요청에 따라 여러 스레드에서 하나의 오브젝트를 공유해 동시에 사용한다. 
* 스프링에서는 디자인 패턴에 소개된 싱글톤 패턴을 사용하지 않는다.

### 싱글톤 패턴의 한계
#### 디자인 패턴의 싱글톤 구현 방법 
* 클래스 밖에서 오브젝트를 생성하지 못하도록 생성자를 private로 만든다.
* 자신과 같은 타입의 스태틱 필드를 정의하고 저장한다.
* 스태틱 팩토리 메소드 getInstance()를 만들고 최초로 호출되는 시점에 한번만 오브젝트가 만들어지게 된다. 또는 스태틱 필드의 초기값으로 미리 생성해둔다. 
* 한번 오브젝트가 만들어지고 난 후에는 getInstance() 메소드를 통해 이미 만들어진 오브젝트를 넘겨준다. 
```java
public class SingletonUserDao {
	private static SingletonUserDao INSTANCE;

	private SingletonUserDao(){
		
	}
	
	public static synchronized SingletonUserDao getInstance(){
		if(INSTANCE == null){
			INSTANCE = new SingletonUserDao();
		}
		
		return INSTANCE;
	}
}
```

##### 싱글톤 패턴의 문제 
* private 생성자를 갖고 있기 때문에 상속할 수 없다. 
* 싱글톤은 테스트하기 힘들다.
	* 싱글톤은 만들어지는 방식이 제한적이기 때문에 테스트에 사용될 때 목 오브젝트 등으로 대체하기 힘들다. 
* 서버환경에서는 싱글톤이 하나만 만들어지는 것을 보장하지 못한다.
	* 여러 개의 JVM에 분산돼서 설치가 되는 경우 각각 독립적인 오브젝트가 생성되기 때문
* 싱글톤의 사용은 전역 상태를 만들 수 있기 때문에 바람직하지 못하다.
	* 객체지향 프로그래밍에서는 아무 객체나 자유롭게 접근하고 수정하고 공유할 수 있는 전역 객체를 권장하지 않는다. 

### 싱글톤 레지스트리
* private 생성자를 사용하지 않고 싱글톤으로 활용하게 해준다.
* 생성과 관계설정, 사용 등에 대한 제어권을 컨테이너에게 넘기면 싱글톤 방식으로 만들어 관리 해준다. 
* 상태정보를 내부에 갖고 있지 않은 무상태 방식으로 만들어야 한다. 
* 스프링 빈의 기본 스코프는 싱글톤이다. 

# 의존관계 주입(DI)


