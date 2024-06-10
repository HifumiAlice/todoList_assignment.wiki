Todo에서는 단건 생성, id로 단건 조회, 전체 조회, 단건 수정, 단건 삭제를 합니다.

-----------------------------
### 목차
[전체 Code](#Code)

[생성하기](#생성하기)

[조회하기](#조회하기)

[수정하기](#수정하기)

[삭제하기](#삭제하기)

--------------------------
### Code

<details>
<summary> TodoController </summary>
<div markdown="1">

    @RequestMapping("/todos")
    @RestController
    class TodoController(private val todoService: TodoService) {
    
        @PostMapping()
        fun createTodo(
            @AuthenticationPrincipal member: MemberDetails?,
            @RequestBody request: TodoCreateRequest,
        ): ResponseEntity<TodoResponse> {
    
            return ResponseEntity.status(HttpStatus.CREATED)
                .body(todoService.createTodo(request, member))
        }
    
        @GetMapping()
        fun getTodos(
            @RequestParam(required = false, value = "orderByTime") orderByTime: Boolean = true,
            @RequestParam(required = false, value = "findMemberId") memberId: Long?
        ): ResponseEntity<List<TodoResponse>> {
            return ResponseEntity
                .status(HttpStatus.OK)
                .body(todoService.getTodos(orderByTime, memberId))
        }
    
        @GetMapping("/{id}")
        fun getTodo(
            @AuthenticationPrincipal member: MemberDetails?,
            @PathVariable id: Long
        ): ResponseEntity<TodoResponse> {
            return ResponseEntity
                .status(HttpStatus.OK)
                .body(todoService.getTodoById(id))
        }
    
        @PutMapping("/{id}")
        fun updateTodo(
            @AuthenticationPrincipal member: MemberDetails?,
            @PathVariable("id") id: Long,
            @RequestParam(name = "achievement") achievement: Boolean = false,
            @RequestBody request: TodoUpdateRequest
        ): ResponseEntity<TodoResponse> {
            return ResponseEntity
                .status(HttpStatus.OK)
                .body(todoService.updateTodoById(id, request, achievement, member))
        }
    
        @DeleteMapping("/{id}")
        fun deleteCardById(
            @AuthenticationPrincipal member: MemberDetails?,
            @PathVariable("id") id: Long,
        ): ResponseEntity<Unit> {
            return ResponseEntity
                .status(HttpStatus.OK)
                .body(todoService.deleteTodoById(id, member))
        }
    
    }
</div>
</details>

<details>
<summary> TodoServiceImpl </summary>
<div markdown="1">

    @Service
    class TodoServiceImpl(
        private val todoRepository: TodoRepository,
        private val commentRepository: CommentRepository,
        private val memberRepository: MemberRepository
    ) : TodoService {
    
        @Transactional
        @PreAuthorize("hasRole('USER')")
        override fun createTodo(request: TodoCreateRequest, memberDetails: MemberDetails?): TodoResponse {
            memberDetails ?: throw UnAuthorizedException()
    
            val member: Member = memberRepository.findByIdOrNull(memberDetails.id) ?: throw ModelNotFoundException(
                "member",
                memberDetails.id
            )
    
            checkRequest(request.title, request.content)
    
            val todo: Todo = Todo(
                title = request.title,
                content = request.content,
                memberId = memberDetails.id
            )
    
            todoRepository.save(todo)
    
            return todo.toResponse(member = member)
        }
    
        @Transactional
        override fun getTodos(orderByTime: Boolean, memberId: Long?): List<TodoResponse> {
    
            return if (memberId != null) {
                val member: Member =
                    memberRepository.findByIdOne(memberId)
                when (orderByTime) {
                    true -> todoRepository.findAllByMemberIdOrderByCreatedAtDesc(memberId)
                        .map { it.toResponse(member = member) }
    
                    false -> todoRepository.findAllByMemberIdOrderByCreatedAtAsc(memberId)
                        .map { it.toResponse(member = member) }
                }
            } else {
                val members: List<Member> = memberRepository.findAll()
                when (orderByTime) {
                    true -> todoRepository.findAllByOrderByCreatedAtDesc()
                        .map { it.toResponse(member = members.find { item -> item.id == it.memberId }!!) }
    
                    false -> todoRepository.findAllByOrderByCreatedAtAsc()
                        .map { it.toResponse(member = members.find { item -> item.id == it.memberId }!!) }
                }
            }
    
        }
    
        override fun getTodoById(id: Long): TodoResponse {
    
            val todo: Todo = todoRepository.findByIdOrNull(id) ?: throw ModelNotFoundException("todo", id)
            val members: List<Member> = memberRepository.findAll()
            return todo.toResponseWithComments(members.find { it.id == todo.memberId }!!, members)
    
        }
    
        @Transactional
        @PreAuthorize("hasRole('USER')")
        override fun updateTodoById(
            id: Long,
            request: TodoUpdateRequest,
            achievement: Boolean,
            memberDetails: MemberDetails?
        ): TodoResponse {
    
            memberDetails ?: throw UnAuthorizedException()
    
            val todo: Todo = todoRepository.findByIdOrNull(id) ?: throw ModelNotFoundException("todo", id)
    
            if (memberDetails.id != todo.memberId) throw UnAuthorizedException()
    
            if (todo.achievement) throw IllegalStateException("Already achievement is true")
    
            if (achievement) todo.achievement = true
            else {
                checkRequest(request.title, request.content)
    
                todo.title = request.title
                todo.content = request.content
            }
    
            todoRepository.save(todo)
    
            return todo.toResponse(memberRepository.findByIdOne(todo.memberId))
        }
    
        @Transactional
        @PreAuthorize("hasRole('USER')")
        override fun deleteTodoById(id: Long, memberDetails: MemberDetails?) {
    
            memberDetails ?: throw UnAuthorizedException()
    
            val todo: Todo = todoRepository.findByIdOrNull(id) ?: throw ModelNotFoundException("todo", id)
            if (todo.memberId != memberDetails.id) throw UnAuthorizedException()
            todoRepository.delete(todo)
    
        }
    
        fun checkRequest(title: String, content: String) {
            if (title.isEmpty() || title.length > 200) throw IllegalArgumentException("Invalid title that is empty or long")
            if (content.isEmpty() || content.length > 1000) throw IllegalArgumentException("Invalid content that is empty or long")
        }
    
    }

</div>
</details>

<details>
<summary> Todo(Entity) </summary>
<div markdown="1">


    @Entity
    @Table(name = "todo")
    class Todo(
        @Column(name = "title", nullable = false)
        var title: String = "",
    
        @Column(name = "content", nullable = false)
        var content: String = "",
    
        @Column(name = "created_at", nullable = false)
        var createdAt: LocalDateTime = LocalDateTime.now(),
    
        @Column(name = "member_id", nullable = false)
        var memberId: Long,
    
        @Column(name = "achievement", nullable = false)
        var achievement: Boolean = false,
    
        @OneToMany(cascade = [(CascadeType.ALL)], fetch = FetchType.LAZY, orphanRemoval = true)
        @JoinColumn(name = "todo_id", nullable = false)
        var comments: MutableList<Comment> = mutableListOf()
    ) {
    
        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        var id: Long? = null
    
        fun addComment(comment: Comment) {
            this.comments.add(comment)
        }
    
        fun removeComment(comment: Comment) {
            this.comments.remove(comment)
        }
    
    }
    
    fun Todo.toResponse(member: Member): TodoResponse {
        return TodoResponse(
            id = id!!,
            title = title,
            content = content,
            createdAt = createdAt,
            member = member.toResponse(),
            achievement = achievement
        )
    }
    
    fun Todo.toResponseWithComments(member: Member, members: List<Member>): TodoResponse {
        return TodoResponse(
            id = id!!,
            title = title,
            content = content,
            createdAt = createdAt,
            member = member.toResponse(),
            achievement = achievement,
            comments = comments.map { it.toResponse(members.find { item -> it.memberId == item.id }!!) }.toList()
        )
    }

</div>
</details>


<details>
<summary> TodoResponse </summary>
<div markdown="1">

    data class TodoResponse(
        val id: Long,
        val title: String,
        val content: String,
        @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd HH:mm:ss", timezone = "Asia/Seoul")
        val createdAt: LocalDateTime,
        val member: MemberResponse,
        val achievement: Boolean = false,
        val comments: List<CommentResponse> = listOf()
    )

</div>
</details>


</div>
</details>

--------------------------------

### 생성하기

<details>
<summary> TodoController </summary>
<div markdown="1">

    @PostMapping()
    fun createTodo(
        @AuthenticationPrincipal member: MemberDetails?,
        @RequestBody request: TodoCreateRequest,
    ): ResponseEntity<TodoResponse> {

        return ResponseEntity.status(HttpStatus.CREATED)
            .body(todoService.createTodo(request, member))
    }

</div>
</details>

<details>
<summary> TodoCreateRequest </summary>
<div markdown="1">

    data class TodoCreateRequest(
        val title: String,
        val content: String
    )

</div>
</details>

<details>
<summary> TodoService </summary>
<div markdown="1">

    @Transactional
    @PreAuthorize("hasRole('USER')")
    override fun createTodo(request: TodoCreateRequest, memberDetails: MemberDetails?): TodoResponse {
        memberDetails ?: throw UnAuthorizedException()

        val member: Member = memberRepository.findByIdOrNull(memberDetails.id) ?: throw ModelNotFoundException(
            "member",
            memberDetails.id
        )

        checkRequest(request.title, request.content)

        val todo: Todo = Todo(
            title = request.title,
            content = request.content,
            memberId = memberDetails.id
        )

        todoRepository.save(todo)

        return todo.toResponse(member = member)
    }

</div>
</details>

+ Controller에서는 TodoCreateRequest를 통해서 제목, 내용을 요청받습니다.
+ Service에서 로그인 한 사용자가 정상인지 확인 후 제목, 내용이 올바른 값인지 검사 후 문제가 없으면 DB에 저장합니다.
+ 저장이 완료 되면 TodoResponse를 반환합니다.

-----------------------

### 조회하기

<details>
<summary> TodoController </summary>
<div markdown="1">

    @GetMapping()
    fun getTodos(
        @RequestParam(required = false, value = "orderByTime") orderByTime: Boolean = true,
        @RequestParam(required = false, value = "findMemberId") memberId: Long?
    ): ResponseEntity<List<TodoResponse>> {
        return ResponseEntity
            .status(HttpStatus.OK)
            .body(todoService.getTodos(orderByTime, memberId))
    }
    
    @GetMapping("/{id}")
    fun getTodo(
        @AuthenticationPrincipal member: MemberDetails?,
        @PathVariable id: Long
    ): ResponseEntity<TodoResponse> {
        return ResponseEntity
            .status(HttpStatus.OK)
            .body(todoService.getTodoById(id))
    }


</div>
</details>

<details>
<summary> TodoService </summary>
<div markdown="1">

    @Transactional
    override fun getTodos(orderByTime: Boolean, memberId: Long?): List<TodoResponse> {

        return if (memberId != null) {
            val member: Member =
                memberRepository.findByIdOne(memberId)
            when (orderByTime) {
                true -> todoRepository.findAllByMemberIdOrderByCreatedAtDesc(memberId)
                    .map { it.toResponse(member = member) }

                false -> todoRepository.findAllByMemberIdOrderByCreatedAtAsc(memberId)
                    .map { it.toResponse(member = member) }
            }
        } else {
            val members: List<Member> = memberRepository.findAll()
            when (orderByTime) {
                true -> todoRepository.findAllByOrderByCreatedAtDesc()
                    .map { it.toResponse(member = members.find { item -> item.id == it.memberId }!!) }

                false -> todoRepository.findAllByOrderByCreatedAtAsc()
                    .map { it.toResponse(member = members.find { item -> item.id == it.memberId }!!) }
            }
        }

    }

    override fun getTodoById(id: Long): TodoResponse {

        val todo: Todo = todoRepository.findByIdOrNull(id) ?: throw ModelNotFoundException("todo", id)
        val members: List<Member> = memberRepository.findAll()
        return todo.toResponseWithComments(members.find { it.id == todo.memberId }!!, members)

    }

</div>
</details>

+ 전체 조회에서는 2가지를 파라미터로 받습니다.
  1. 작성자 : String --> 기본값 : ""
  2. 시간 정렬 : Boolean --> 기본값 : true
+ 작성자를 입력하면 작성자만 검색해서 반환합니다. --> 만약 작성자가 없으면 비어있는 값을 반환합니다.
+ 시간 정렬은 true일 경우 내림차순, false일 경우 오름차순으로 정렬됩니다.
+ 파라미터를 둘 다 입력하지 않을 경우 전체조회 시간 내림차순으로 정렬되어서 반환됩니다.
+ 댓글은 있거나 없거나 빈 값으로 반환됩니다.

+ 단건 조회에서는 id를 파라미터로 입력받습니다.
+ 만약 id가 없으면 없는 Todo라고 에러메시지가 반환됩니다.
+ 조회에 성공하면 Todo에 있는 댓글 전체를 함께 반환합니다.
+ 댓글이 없으면 빈 값으로 반환됩니다.

------------------------------

### 수정하기

<details>
<summary> TodoController </summary>
<div markdown="1">

    @PutMapping("/{id}")
    fun updateTodo(
        @AuthenticationPrincipal member: MemberDetails?,
        @PathVariable("id") id: Long,
        @RequestParam(name = "achievement") achievement: Boolean = false,
        @RequestBody request: TodoUpdateRequest
    ): ResponseEntity<TodoResponse> {
        return ResponseEntity
            .status(HttpStatus.OK)
            .body(todoService.updateTodoById(id, request, achievement, member))
    }

</div>
</details>

<details>
<summary> TodoUpdateRequest </summary>
<div markdown="1">

    data class TodoUpdateRequest (
        val title : String,
        val content : String
    )

</div>
</details>


<details>
<summary> TodoService </summary>
<div markdown="1">

    @Transactional
    @PreAuthorize("hasRole('USER')")
    override fun updateTodoById(
        id: Long,
        request: TodoUpdateRequest,
        achievement: Boolean,
        memberDetails: MemberDetails?
    ): TodoResponse {

        memberDetails ?: throw UnAuthorizedException()

        val todo: Todo = todoRepository.findByIdOrNull(id) ?: throw ModelNotFoundException("todo", id)

        if (memberDetails.id != todo.memberId) throw UnAuthorizedException()

        if (todo.achievement) throw IllegalStateException("Already achievement is true")

        if (achievement) todo.achievement = true
        else {
            checkRequest(request.title, request.content)

            todo.title = request.title
            todo.content = request.content
        }

        todoRepository.save(todo)

        return todo.toResponse(memberRepository.findByIdOne(todo.memberId))
    }

</div>
</details>

+ 수정하기는 TodoUpdateRequest와 achievement를 파라미터로 받습니다.
+ TodoUpdateRequest는 제목, 내용을 수정할 수 있습니다.
+ Achievement는 Todo를 달성했는지 여부입니다. 기본 값은 false입니다.
+ id를 지정하면 Todo가 있는지 확인 후 없으면 에러 메시지를 반환합니다.
+ 로그인 한 사용자가 게시글 작성자와 다르다면 에러 메시지를 반환합니다.
+ Todo의 achievement가 true라면 Todo 내용을 수정하지 못합니다.
+ 파라미터 achievement가 true이면 Todo 달성여부를 true로 변경합니다.
+ 파라미터 achievement가 false이면 Todo의 제목, 내용, 작성자를 수정합니다. 


--------------------------------------------

### 삭제하기

<details>
<summary> TodoController </summary>
<div markdown="1">

    @DeleteMapping("/{id}")
    fun deleteCardById(
        @AuthenticationPrincipal member: MemberDetails?,
        @PathVariable("id") id: Long,
    ): ResponseEntity<Unit> {
        return ResponseEntity
            .status(HttpStatus.OK)
            .body(todoService.deleteTodoById(id, member))
    }

</div>
</details>

<details>
<summary> TodoService </summary>
<div markdown="1">

    @Transactional
    @PreAuthorize("hasRole('USER')")
    override fun deleteTodoById(id: Long, memberDetails: MemberDetails?) {

        memberDetails ?: throw UnAuthorizedException()

        val todo: Todo = todoRepository.findByIdOrNull(id) ?: throw ModelNotFoundException("todo", id)
        if (todo.memberId != memberDetails.id) throw UnAuthorizedException()
        todoRepository.delete(todo)

    }

    fun checkRequest(title: String, content: String) {
        if (title.isEmpty() || title.length > 200) throw IllegalArgumentException("Invalid title that is empty or long")
        if (content.isEmpty() || content.length > 1000) throw IllegalArgumentException("Invalid content that is empty or long")
    }

</div>
</details>

+ 삭제할 Todo의 id를 입력하면 삭제를 시도합니다.
+ 로그인 한 사용자가 게시글 작성자와 다르면 에러 메시지를 반환합니다.
+ 만약 해당 id의 Todo가 없으면 에러 메시지를 반환합니다.