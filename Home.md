* Different tools: 
1. Junit - Unit Testing - where individual unit or component is tested.
2. Mockito - Used in the unit tested when unit is tested and has dependency on third Party calls
3. Jacoco - Code Coverage - Degree of how much we have tested
4. Sonarqube - Code Quality and coding standards
5. Mutation Testing - 
6. Integration testing - 

* Junit 5 or Jupiter API 
* * Java 8 support and It has different style of testing,architecure and annotation difference
* * It has three Jars - Junit Platform + Jupiter + Vintage
* * Life Cycle of Junit -
* * * @BeforeAll,@AfterAll,@BeforeEach,@AfterEach
* * @Test,@AssertEquals,@AssertThrows,@AssertTimeOut,@AssertAll() -> multiple test cases,@Nested - combine two cases,@Repeated(10) -> Number of times test will be executed
* * @TestMethodOrder(MethodOrderer.OrderAnnotation.class) on class, @Order(1) on @test method
* Mockito - Mocking framework for java and substitues for real objects
* * @InjectMocks - same like new A()
* * Mockito.mock(B.class) -> another dependency in the class A
* * Mockito.when(testing.test("abc")).thenReturn("Some value")  
