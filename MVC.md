### Controller
```java
    @GetMapping("/chat")
    public String getHomePage(@ModelAttribute("newMessage") ChatForm newMessage, Model model){
        model.addAttribute("chatMessages", messageService.getChatMessages());
        return "chat";
    }
    @PostMapping("/chat")
    public String addMessage(@ModelAttribute("newMessage") ChatForm newMessage, Model model){
        messageService.addMessage(newMessage);
        model.addAttribute("chatMessages", messageService.getChatMessages());
        return "chat";
    }
    
```
### template
Object name must be same with @ModelAttribute
```xml
<form th:object = "${newMessage}" th:action="@{/chat}" action="#" method="post">
    <label for="username">Username:</label>
    <input id="username" type="text" th:field="*{username}">
    <label for="messageText">Message</label>
    <input id="messageText" type="text" th:field="*{messageText}">
    <label for="messageType">Meesage Type:</label>
    <select id="messageType" th:field="*{messageType}">
        <option th:each="type :${allMessageTypes}"
                th:value = "${type}"
                th:text = "${type}">
    </select>
    <input type="submit">
</form>
```

DELETE
```xml
<tr th:each="file : ${files}">
  <td>                                        
    <a target="{file.fileName}" class="btn btn-success" th:href="@{/file/view/{fileId}(fileId=${file.fileId})}">View</a>      
    <a class="btn btn-danger" th:href="@{/file/{fileId} (fileId=${file.fileId})}">Delete</a>
  </td>                                    
  <th scope="row" th:text="${file.fileName}">ExampleFile.txt</th>
</tr>
```
```java
    @GetMapping("/file/delete/{fileId}")
    public String delete(@PathVariable int fileId, Model model) {
        fileService.delete(fileId);
        model.addAttribute("files",fileService.getAllFiles());
        return "home";
    }
```