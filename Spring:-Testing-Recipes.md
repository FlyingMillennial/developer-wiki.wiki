In general my test philosophy is to test your code, not your framework.  These recipes reflect that, and while they are less contextual than some, they're easier to write and maintain than tests that tap more deeply into the spring framework.

## Basic Test Snippet

This snippet uses Mockito to inject mocks into our class under test and verify that those mocks were called.

```java
// Test annotation for the individual tests
import org.junit.jupiter.api.Test;
// Extension annotation to decorate this class
import org.junit.jupiter.api.extension.ExtendWith;
// Mockito extension to make everything work
import org.mockito.junit.jupiter.MockitoExtension;
// Defines the class that Mockito should attempt to inject mocks into
import org.mockito.InjectMocks;
// Defines the mocks that Mockito should attempt to inject
import org.mockito.Mock;
// This gets us all our when/then/etc
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
public class SomeControllerTest {


    @InjectMocks
    SomeController someController;

    @Mock
    SomeService someService;

    @Test
    public void someControllerShouldCallSomeService() {
        //Arrange
        when(someService.someCall()).thenReturn(any());

        //Act
        someController.someEndpoint();

        //Assert
        verify(someService, times(1)).someCall();
    }
}
```

## Testing Exception Handlers

Basically you just mock the controller or service method to either throw a method directly or call them with data you know will trigger the exception.  Wrap the call in a try/catch/catch, and if the exception that was thrown is caught the test fails as it means YOUR code didn't properly convert the exception.

```java
    @InjectMocks
    SomeController someController;

    @Mock
    SomeService someService;

    @Test
    public void someControllerShouldCallSomeService() {
        //Arrange
        when(someService.someCall()).thenThrow(new Exception());

        //Act / Assert
        try {
           someController.someEndpoint();
        } catch(SomeCustomException e) {
           System.out.println("customExceptionTest passed")
        } catch(Exception e) {
           Assertions.fail("Exception was not converted into SomeCustomException")
        }
       


```