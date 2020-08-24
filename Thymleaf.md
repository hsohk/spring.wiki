# Text
> ## th:text
>`<h1 th:text = "${msg}">`

# Iteration
## th:each
`<h1 th:each = "msg : ${greetings}" th:text = "${msg}">`

# Conditional
## th:if / th:else
```xml
<h1 th:unless="${msg.contains('goodby')" th:text="${msg}">
```
```java
model.addAttribute("greetings", this.messageListService.getMessages());
```
# Reference
[Thymleaf Tutorial](https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html#introducing-thymeleaf)<br>
[Thymleaf Syntext](https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html#standard-expression-syntax)<br>
[Spring expression language](https://docs.spring.io/spring/docs/4.3.10.RELEASE/spring-framework-reference/html/expressions.html)