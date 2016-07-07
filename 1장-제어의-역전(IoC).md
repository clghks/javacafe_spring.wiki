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

