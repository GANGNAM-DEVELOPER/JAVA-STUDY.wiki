![](https://t1.daumcdn.net/cfile/tistory/99B0BE4C5F1E40AE01)

## N+1 문제란?

A 엔티티와 B 엔티티가 1:N 관계일 때, 1개의 A 엔티티를 조회할 때마다 

A에 참조되고 있는 N개의 B 엔티티가 N개의 독립적인 쿼리를 통해 조회되는 현상

## N+1 문제가 문제가 되는 이유?
A 엔티티와 A 엔티티를 참조하고 있는 N개의 B 엔티티 모두를 1개의 쿼리로도 조회할 수 있는데,

JPA 엔티티의 fetch 전략을 LAZY로 설정하면 N+1개의 쿼리를 통해 조회된다. 

(A 엔티티 조회 1번 + N개의 B 엔티티 LAZY 조회 N번)

N번의 쿼리가 더 실행되기 때문에 데이터 조회 속도가 늦어지게 된다.

## 예시 코드
![](https://t1.daumcdn.net/cfile/tistory/9993A14C5F1E42FA05)
```java
@Entity
@Getter
@NoArgsConstructor
public class Academy {

    @Id
    @GeneratedValue
    private Long id;

    private String name;

    @OneToMany(cascade = CascadeType.ALL)
    @JoinColumn(name="academy_id")
    private List<Subject> subjects = new ArrayList<>();

    @Builder
    public Academy(String name, List<Subject> subjects) {
        this.name = name;
        if(subjects != null){
            this.subjects = subjects;
        }
    }

    public void addSubject(Subject subject){
        this.subjects.add(subject);
        subject.updateAcademy(this);
    }
}
```
```java
@Entity
@Getter
@NoArgsConstructor
public class Subject {

    @Id
    @GeneratedValue
    private Long id;

    private String name;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "academy_id", foreignKey = @ForeignKey(name = "FK_SUBJECT_ACADEMY"))
    private Academy academy;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "teacher_id", foreignKey = @ForeignKey(name = "FK_SUBJECT_TEACHER"))
    private Teacher teacher;

    @Builder
    public Subject(String name, Academy academy, Teacher teacher) {
        this.name = name;
        this.academy = academy;
        this.teacher = teacher;
    }

    public void updateAcademy(Academy academy){
        this.academy = academy;
    }
}
```
```java
@Entity
@Getter
@NoArgsConstructor
public class Teacher {

    @Id
    @GeneratedValue
    private Long id;

    private String name;

    public Teacher(String name) {
        this.name = name;
    }
}
```
```java
@Service
@Slf4j
public class AcademyService {

    private AcademyRepository academyRepository;

    public AcademyService(AcademyRepository academyRepository) {
        this.academyRepository = academyRepository;
    }

    @Transactional(readOnly = true)
    public List<String> findAllSubjectNames(){
        return extractSubjectNames(academyRepository.findAll());
    }

    /**
     * Lazy Load를 수행하기 위해 메소드를 별도로 생성
     */
    private List<String> extractSubjectNames(List<Academy> academies){
        log.info(">>>>>>>>[모든 과목을 추출한다]<<<<<<<<<");
        log.info("Academy Size : {}", academies.size());

        return academies.stream()
                .map(a -> a.getSubjects().get(0).getName())
                .collect(Collectors.toList());
    }
}
```
여기서 서비스의 findAllSubjectNames를 호출하면 어떻게 될까? 아래 코드에서 테스트해보자
```java
@RunWith(SpringRunner.class)
@SpringBootTest
public class AcademyServiceTest {

    @Autowired
    private AcademyRepository academyRepository;

    @Autowired
    private AcademyService academyService;

    @After
    public void cleanAll() {
        academyRepository.deleteAll();
    }

    @Before
    public void setup() {
        List<Academy> academies = new ArrayList<>();

        for(int i=0;i<10;i++){
            Academy academy = Academy.builder()
                    .name("강남스쿨"+i)
                    .build();

            academy.addSubject(Subject.builder().name("자바웹개발" + i).build());
            academies.add(academy);
        }

        academyRepository.save(academies);
    }

    @Test
    public void Academy여러개를_조회시_Subject가_N1_쿼리가발생한다() throws Exception {
        //given
        List<String> subjectNames = academyService.findAllSubjectNames();

        //then
        assertThat(subjectNames.size(), is(10));
    }
}
```
academy 전체를 조회하는 쿼리와 

각각의 Academy가 본인들의 subject를 조회하는 쿼리 10개가 발생한 것을 확인할 수 있다.

1번의 쿼리로도 조회 가능한 데이터가 N+1개의 쿼리를 통해 조회됐다.
![](https://t1.daumcdn.net/cfile/tistory/999116495F1E447303)
단 1번의 쿼리를 통해 조회하려면 어떻게 해야 할까?

## N+1 해결 방법 1. Join Fetch (Inner Join)
Join Fetch는 하위 데이터를 Lazy 방식으로 조회하지 않고 Eager 방식으로 조회한다.

먼저 AcademyRepository에 Join Fetch를 적용시킨 메소드를 만든다.
```java
@Query("select a from Academy a join fetch a.subjects")
List<Academy> findAllJoinFetch();
```
![](https://t1.daumcdn.net/cfile/tistory/99BAD1455F1E477307)

만약 Subject의 하위 Entity 까지도 한번에 조회하고 싶다면 

아래와 같이 Join Fecth를 한번 더 추가한다.
```java
@Query("select a from Academy a join fetch a.subjects s join fetch s.teacher")
List<Academy> findAllJoinFetch();
```
![](https://t1.daumcdn.net/cfile/tistory/990B02425F1E476105)

이렇게 Join Fetch를 사용하면 N+1개의 쿼리를 1개의 쿼리로 대체할 수 있다.

한편 Join Fetch는 필드별로 Eager, Lazy 방식을 쿼리에서 표현하기 때문에 코드 수정에 대한 부담이 있다.

## N+1 해결 방법 2. @EntityGraph (Outer Join)

Spring JPA 2.1부터 지원하기 시작한 어노테이션이다.

@EntityGraph의 attributePaths에 쿼리 수행시 즉시 조회할 필드명을 지정하면 Lazy가 아닌 Eager로 조회를 하게 된다.
```java
@EntityGraph(attributePaths = "subjects")
@Query("select a from Academy a")
List<Academy> findAllEntityGraph();
```
@EntityGraph을 사용하면 Join Fetch 방식의 단점이었던 코드 수정에 대한 부담을 어느정도 해결할 수 있다.

원본 쿼리인 select a from Academy a 를 수정하지 않고 Eager/Lazy 필드를 정의할 수 있다.

***

Subject의 하위 Entity 까지도 Eager 방식으로 조회하고 싶다면 attributePaths를 하나 더 지정한다.
```java
@EntityGraph(attributePaths = {"subjects", "subjects.teacher"})
@Query("select a from Academy a")
List<Academy> findAllEntityGraph();
```

## Join Fetch와 @EntityGraph 사용시 주의할 점
Join Fetch와 @EntityGraph는 모두 카테시안 곱(Cartesian Product)이 발생한다.

따라서 Subject의 수 만큼 Academy가 중복 생성되고 중복 생성된 Academy들 모두가 리스트에 저장된다.
***
중복을 해결하는 방법 2가지가 있다.

1. 애초에 중복해서 조회하지 않도록 Query select에 distinct를 사용한다.

Join Fetch
```java
@Query("select DISTINCT a from Academy a join fetch a.subjects s join fetch s.teacher")
List<Academy> findAllWithTeacher();
```
@EntityGraph
```java
@EntityGraph(attributePaths = {"subjects", "subjects.teacher"})
@Query("select DISTINCT a from Academy a")
List<Academy> findAllEntityGraphWithTeacher();
```

2. 조회된 데이터를 List가 아닌 Set에 저장하여 중복되지 않게 저장한다.
```java
@OneToMany(cascade = CascadeType.ALL)
@JoinColumn(name="academy_id")
private Set<Subject> subjects = new LinkedHashSet<>();
//LinkedHashSet을 사용하여 순서를 보장
```

## JPA의 글로벌 Fetch 전략 기본 값
즉시 로딩(EAGER)
- OneToOne
- ManyToOne

지연 로딩(LAZY)
- OneToMany
- ManyToMany