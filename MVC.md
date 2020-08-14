### Controller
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

### template
Object name must be same with @ModelAttribute
`<form th:object = "${newMessage}" th:action="@{/chat}" action="#" method="post">`<br>
`    <label for="username">Username:</label>`<br>
    `<input id="username" type="text" th:field="*{username}">`<br>
    `<label for="messageText">Message</label>`<br>
    `<input id="messageText" type="text" th:field="*{messageText}">`<br>
    `<label for="messageType">Meesage Type:</label>`<br>
    `<select id="messageType" th:field="*{messageType}">`<br>
        `<option th:each="type :${allMessageTypes}"`<br>
                `th:value = "${type}"`<br>
                `th:text = "${type}">`<br>
    `</select>`<br>
    `<input type="submit">`<br>
`</form>`<br>