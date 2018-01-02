* model object 설계시 RealmObject를 extends하는 방법과 RealmModel(interface)을 확장하는 방법이 있는데 
RealmObject를 상속받는 최상위 BaseObject 생성후 BaseObject를 상속받는 객체들로 기존 모델에 수정을 안가하고 사용하려 했으나 
해당 방법은 허용이 안된다(안될 것 같았다. 내부적으로 사용하는 기능들때문에 불가능함). 오로지 Realm만을 사용한다면 RealmObject상속받고 땡하면 가장
간단하다. 하지만 이미 다른 상위 객체를 상속받는 객체에 적용 하려면 RealmModel 인터페이스를 통해서 적용하는 방법을 사용해야 한다.
RealmModel 인터페이스를 implement하고 클래스 접근제어 지시자 위에 annotation으로 RealmClass를 적어줘서 해당 클래스가 RealmClass임을 명시해야한다.
```java
/**
 * Created by kjw on 2018. 1. 2..
 */

@RealmClass
public class Dog implements RealmModel {
    private String name;
    private int age;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }

    @Override
    public String toString() {
        return "Dog{" +
                "name='" + name + '\'' +
                ", age=" + age +
                '}';
    }
}
```

```java
/**
 * Created by kjw on 2018. 1. 2..
 */

@RealmClass
public class Dog extends RealmObject {
    private String name;
    private int age;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }

    @Override
    public String toString() {
        return "Dog{" +
                "name='" + name + '\'' +
                ", age=" + age +
                '}';
    }
}
```