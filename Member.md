Member에서는 회원가입과 로그인 API를 담당합니다.

---------------------

### 목차

[전체코드](#Code)

[회원가입](#회원가입)

[로그인](#로그인)

-------------

### Code

<details>
<summary> Controller </summary>
<div markdown="1">

    @RestController
    @RequestMapping("/members")
    class MemberController(
        private val memberService: MemberService
    ) {
    
        @PostMapping("/signup")
        fun signup(@RequestBody request: MemberCreateRequest): ResponseEntity<MemberResponse> {
            return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(memberService.signUp(request))
        }
    
        @PostMapping("/login")
        fun login(@RequestBody request: LoginRequest) : ResponseEntity<LoginResponse> {
            return ResponseEntity.status(HttpStatus.OK).body(memberService.login(request))
        }
    }

</div>
</details>


<details>
<summary> Service </summary>
<div markdown="1">

    @Service
    class MemberServiceImpl(
        private val memberRepository: MemberRepository,
        private val passwordEncoder: PasswordEncoder,
        private val jwtPlugin: JwtPlugin
    ) : MemberService {
    
        override fun signUp(request: MemberCreateRequest): MemberResponse {

            if (memberRepository.existsByAccount(request.account)) throw AlreadyMemberException()
    
            val member: Member = Member(
                account = request.account,
                password = passwordEncoder.encode(request.password)
            )
    
            memberRepository.save(member)
    
            return member.toResponse()
        }
    
        override fun login(request: LoginRequest): LoginResponse {
            val member: Member = memberRepository.findByAccount(request.account)
                ?: throw IllegalArgumentException("Not found account : ${request.account}")
    
            if (!passwordEncoder.matches(request.password, member.password)) {
                throw IllegalArgumentException("The password is different")
            }
    
            return LoginResponse(jwtPlugin.generateAccessToken(member.id.toString(), member.account, member.role))
        }
    
    }

</div>
</details>

<details>
<summary> Member </summary>
<div markdown="1">

    @Entity
    @Table(name = "members")
    class Member(

        @Column(name = "account", nullable = false)
        val account: String,

        @Column(name = "password", nullable = false)
        var password: String,

        @Column(name = "role", nullable = false)
        var role: String = "USER"

    ) {

        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        var id: Long? = null

    }

    fun Member.toResponse(): MemberResponse {
        return MemberResponse(
            id = id!!,
            account = account,
            role = role
        )
    }

</div>
</details>

------------------

### 회원가입

<details>
<summary> Controller </summary>
<div markdown="1">

    @PostMapping("/signup")
    fun signup(@RequestBody request: MemberCreateRequest): ResponseEntity<MemberResponse> {
        return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(memberService.signUp(request))
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    override fun signUp(request: MemberCreateRequest): MemberResponse {

        if (memberRepository.existsByAccount(request.account)) throw AlreadyMemberException()

        val member: Member = Member(
            account = request.account,
            password = passwordEncoder.encode(request.password)
        )

        memberRepository.save(member)

        return member.toResponse()
    }

</div>
</details>

<details>
<summary> 회원가입 DTO </summary>
<div markdown="1">

    data class MemberCreateRequest (
        val account: String,
        val password: String
    )

</div>
</details>

<details>
<summary> 회원가입 Response </summary>
<div markdown="1">

    data class MemberResponse(
        val id: Long,
        val account: String,
        val role: String
    )

</div>
</details>

+ 회원가입할 때 아이디와 비밀번호를 입력받습니다.
+ 만약 이미 있는 아이디라면 에러 메시지를 반환합니다.
+ 문제가 없다면 아이디와 암호화 한 비밀번호를 저장합니다.
+ 반환할 때는 아이디와 순서와 역할을 반환합니다.

---------------------

### 로그인

<details>
<summary> Controller </summary>
<div markdown="1">

    @PostMapping("/login")
    fun login(@RequestBody request: LoginRequest) : ResponseEntity<LoginResponse> {
        return ResponseEntity.status(HttpStatus.OK).body(memberService.login(request))
    }

</div>
</details>

<details>
<summary> Service </summary>
<div markdown="1">

    override fun login(request: LoginRequest): LoginResponse {
        val member: Member = memberRepository.findByAccount(request.account)
            ?: throw IllegalArgumentException("Not found account : ${request.account}")

        if (!passwordEncoder.matches(request.password, member.password)) {
            throw IllegalArgumentException("The password is different")
        }

        return LoginResponse(jwtPlugin.generateAccessToken(member.id.toString(), member.account, member.role))
    }

</div>
</details>

<details>
<summary> 로그인 DTO </summary>
<div markdown="1">

    data class LoginRequest (
        val account: String,
        val password: String
    )

</div>
</details>

<details>
<summary> 로그인 Response </summary>
<div markdown="1">

    data class LoginResponse (
        val accessToken: String
    )

</div>
</details>

+ 아이디와 비밀번호를 입력 받습니다.
+ 아이디와 비밀번호가 확인이 되면 JWT 토큰을 반환합니다.
