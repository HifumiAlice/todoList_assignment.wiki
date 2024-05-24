Comment에서는 Todo의 댓글 생성, 수정, 삭제를 합니다.

----------------------

### 목차
[전체Code](#Code)

[생성하기](#생성하기)

[수정하기](#수정하기)

[삭제하기](#삭제하기)

------------------

### Code

<details>
<summary> CommentController </summary>
<div markdown="1">

    @RequestMapping("/todos/{id}")
    @RestController
    class CommentController(private val commentService : CommentService) {
    
        @PostMapping()
        fun createComment(@PathVariable id : Long, @RequestBody request : CommentCreateRequest) : ResponseEntity<CommentResponse> {
            return ResponseEntity.status(HttpStatus.CREATED).body(commentService.createComment(id, request))
        }
    
        @PutMapping("/{comment-id}")
        fun updateComment(@PathVariable id : Long, @PathVariable(name = "comment-id") commentId : Long,
                          @RequestBody request : CommentUpdateRequest)
        : ResponseEntity<CommentResponse> {
            return ResponseEntity.status(HttpStatus.OK).body(commentService.updateComment(id, commentId, request ))
        }
    
        @DeleteMapping("/{comment-id}")
        fun deleteComment(@PathVariable id : Long, @PathVariable(name = "comment-id") commentId : Long,
                          @RequestBody request : CommentDeleteRequest
        ) : ResponseEntity<Unit> {
            return ResponseEntity.status(HttpStatus.OK).body(commentService.deleteComment(id, commentId, request))
        }
    
    }

</div>
</details>

<details>
<summary> CommentService </summary>
<div markdown="1">

    @Service
    class CommentServiceImpl(
        private val todoRepository : TodoRepository,
        private val commentRepository : CommentRepository
    
    ) : CommentService {
    
        @Transactional
        override fun createComment(id: Long, request: CommentCreateRequest): CommentResponse {
    
            val todo : Todo = todoRepository.findByIdOrNull(id) ?: throw ModelNotFoundException("todo", id)
    
            if (request.writer.isEmpty()) throw IllegalArgumentException("Please comment writer")
            if (request.password.isEmpty()) throw IllegalArgumentException("Password cannot be empty")
    
            val comment : Comment = Comment(
                comment = request.comment,
                password = request.password,
                writer = request.writer
            )
    
            todo.addComment(comment)
            commentRepository.save(comment)
    
            return comment.toResponse()
        }
    
        @Transactional
        override fun updateComment(id: Long,commentId : Long, request: CommentUpdateRequest): CommentResponse {
    
            val todo : Todo = todoRepository.findByIdOrNull(id) ?: throw ModelNotFoundException("todo", id)
            val comment : Comment = commentRepository.findByIdOrNull(commentId) ?: throw ModelNotFoundException("comment", commentId)
    
            val isCommentBelongTodo : (it : Comment) -> Boolean = {it -> it==comment}
    
            todo.comments.find (isCommentBelongTodo) ?: throw IllegalStateException("Todo doesn't have comment")
    
            if (request.writer != comment.writer) {
                throw IllegalStateException("Wrong writer")
            } else if (request.password != comment.password) {
                throw IllegalStateException("Wrong password")
            }
    
            comment.comment = request.comment
            commentRepository.save(comment)
            return comment.toResponse()
        }
    
        @Transactional
        override fun deleteComment(id: Long, commentId : Long, request : CommentDeleteRequest) : Unit{
    
            val todo : Todo = todoRepository.findByIdOrNull(id) ?: throw ModelNotFoundException("todo", id)
            val comment : Comment = commentRepository.findByIdOrNull(commentId) ?: throw ModelNotFoundException("comment", commentId)
    
            todo.comments.find { it == comment } ?: throw IllegalStateException("Todo doesn't have comment")
    
    
            if (request.writer != comment.writer || request.password != comment.password)
                throw IllegalStateException("Wrong writer or password")
    
            todo.removeComment(comment)
            todoRepository.save(todo)
    
        }
    }

</div>
</details>

<details>
<summary> Comment </summary>
<div markdown="1">

    @Entity
    @Table(name = "comment")
    class Comment (
    
        @Column(name = "comment", nullable = false)
        var comment : String,
    
        @Column(name = "writer", nullable = false)
        var writer : String,
    
        @Column(name = "password", nullable = false)
        var password : String
    ) {
        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        var id : Long? = null
    }
    
    fun Comment.toResponse() : CommentResponse {
        return CommentResponse(
            id = id!!,
            comment = comment,
            commentWriter = writer
        )
    }

</div>
</details>

<details>
<summary> CommentResponse </summary>
<div markdown="1">

    data class CommentResponse (
        val id : Long,
        val comment : String,
        val commentWriter : String
    )

</div>
</details>

-----------------

### 생성하기

<details>
<summary> CommentController </summary>
<div markdown="1">

    @PostMapping()
    fun createComment(@PathVariable id : Long, @RequestBody request : CommentCreateRequest) : ResponseEntity<CommentResponse> {
        return ResponseEntity.status(HttpStatus.CREATED).body(commentService.createComment(id, request))
    }

</div>
</details>

<details>
<summary> CommentService </summary>
<div markdown="1">

    @Transactional
    override fun createComment(id: Long, request: CommentCreateRequest): CommentResponse {

        val todo : Todo = todoRepository.findByIdOrNull(id) ?: throw ModelNotFoundException("todo", id)

        if (request.writer.isEmpty()) throw IllegalArgumentException("Please comment writer")
        if (request.password.isEmpty()) throw IllegalArgumentException("Password cannot be empty")

        val comment : Comment = Comment(
            comment = request.comment,
            password = request.password,
            writer = request.writer
        )

        todo.addComment(comment)
        commentRepository.save(comment)

        return comment.toResponse()
    }

</div>
</details>

<details>
<summary> CommentCreateRequest </summary>
<div markdown="1">

    data class CommentCreateRequest (
        val comment : String,
        val writer : String,
        val password : String
    )

</div>
</details>

+ Todo id를 입력받습니다. --> id에 해당하는 Todo가 없으면 에러 메시지를 반환합니다.
+ 작성자와 비밀번호가 비어있으면 입력하라고 에러 메시지를 반환합니다.
+ 문제가 없으면 댓글을 저장하고 CommentResponse를 반환합니다.



-----------

### 수정하기




------------

### 삭제하기



