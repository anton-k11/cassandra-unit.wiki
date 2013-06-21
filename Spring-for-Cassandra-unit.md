

```
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration
@TestExecutionListeners({ CassandraUnitTestExecutionListener.class })
@CassandraUnit
public class MyCassandraUnitTest {

  @Test
  public void should_work() {
  }

}

```

