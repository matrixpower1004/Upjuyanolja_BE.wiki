Welcome to the Upjuyanolja_BE wiki!

- Code Convention
    
    ## 1. Controller
    
    ### ① Class
    
    **명명 규칙(Naming)**
    
    - 명사 + Controller
    - 파스칼 표기법(PascalCase) 사용
    - 예)BoardController
    
    **선언 어노테이션**
    
    - @Slf4j(필요할 경우)
    - @RestController
    - @RequestMapping(Option)
        - Option은 도메인은 기본 경로로 지정한다.
    - @RequiredArgsConstructor - 권장
    
    ```java
    @Slf4j // 선택
    @RestController
    @RequestMapping("/v1/domain")
    @RequiredArgsConstructor
    public class DomainController{
    	...
    }
    ```
    
    **의존성 주입(Dependency Injection)**
    
    - **@ReuiredArgsConstructor을 통한 생성자 주입(Constructor-based injection)을 기본으로 사용한다.**
    - 필요에 따라 생성자를 직접 생성하고, 추가 설정을 적용
    
    ```java
    private OptionUtils utils;
    
    @Autowired
    public void DomainController(@Nullable OptionUtils utils) {
        this.utils= utils;
    }
    ```
    
    ### ② Method
    
    **선언 어노테이션**
    
    - 지원하는 메서드 타입이 하나라면, 반드시 대응 매핑 어노테이션을 사용한다.
        - @GetMapping
        - @PostMapping
        - @PutMapping
        - @DeleteMapping
        - @PatchMapping
    - URL이름에는 Get,Post,Put,Delete,fetch 등의 용어가 들어가지 않도록 한다.
    - 지원하는 메서드 타입이 두 가지 이상 이라면 @RequestMapping 을 사용하고, 반드시 메서드 타입 옵션을 지정한다.
    
    **매개변수**
    
    - 매개변수 타입으로 Map 계열을 사용하면 안된다.
    - 이외에 Spring Framework에서 제공하는 매개변수 타입은 모두 사용할 수 있다.
    - 요청(Request)과 응답(Response)에는 그에 대응되는 DTO를 생성해서 사용한다.
        - DomainSaveRequest, DomainSaveResponse - `class` 사용
        (DTO 생성 시 내부 클래스는 생성하지 않는다.)
        - DomainRequest.Save, DomainRequest.Update,…등으로 하는 것도 좋음
    - 파라미터의 개수가 3개를 초과하거나 20자가 넘어가는 경우 각 파라미터를 개행한다.
        
        ```java
        // 파라미터의 개수가 2개 이하 경우
        public String find(int id, String name) {
        		...
        }
        
        // 파라미터의 개수가 3개 이상이거나 20자가 넘어가 경우
        public String find(
              int id,
        			FindRequest findRequest
        ) {
        		...
        }
        ```
        
    
    ### ③ Controller Response Form
    
    - ApiResponse의 static method를 사용한다.
        - ApiResponse
            
            ```java
            public class ApiResponse {
            
                public static <T> ResponseEntity<SuccessResponse<T>> success(
                    HttpStatus status,
                    SuccessResponse<T> body
                ) {
                    return ResponseEntity.status(status).body(body);
                }
            
                public static <T> ResponseEntity<FailResponse<T>> error(
                    HttpStatus status,
                    FailResponse<T> responseDto
                ) {
                    return ResponseEntity.status(status).body(responseDto);
                }
            
                @Builder
                public record SuccessResponse<T>(String message, T object) {
            
                }
            
                @Builder
                public record FailResponse<T>(int code, String message) {
            
                }
            }
            ```
            
        - 성공
            - data : T타입
            
            ```java
            return ApiResponse.success(HttpStatus.OK, memberService.get(memberId));
            ```
            
        - 실패
            - code: 서비스 코드
            - message: 에러 Description
            
            ```java
            return ApiResponse.success(HttpStatus.BAD_REQUEST, ResponseDto.builder()
            								.code(ServiceStatus.XXXX_BAD_REQUEST)
            								.message("XXXX가 잘못된 요청입니다.")
                            .build());
            ```
            
    
    ## 2. Service
    
    ### ① Class
    
    **명명 규칙**
    
    - 명사 + Service
    - 파스칼 표기법(PascalCase) 사용
    - 기본적으로 인터페이스를 사용하지 않지만, 필요에 따라 인터페이스 사용할 수 있다.
    
    **선언 어노테이션**
    
    - @Service
    - @RequiredArgsConstructor - 권장
    - @Transactional && @Transactional(readOnly = true) 필요한 거 써주기
    
    ```java
    @Service
    @RequiredArgsConstructor
    public class DomainService {
    	...
    }
    ```
    
    **의존 주입**
    
    - Controller와 동일하다.
    
    ### ② Transaction
    
    - 메서드 레벨에 `@Transactional(readOnly=true)` 선언
    - 데이터 변경이 필요한 메서드만 `@Transaction` 선언
    
    ## 3. DTO
    
    ### ① Class
    
    **명명 규칙**
    
    - 명사 + 동작( + Request or Response)
    - 예) BoardCreateRequest, BoardCreateResponse
    
    ```bash
    dto
    |---- request(폴더)
    |      |----update(폴더)
    |           |----BoardRequest.java
    |---- response(폴더)
    |      |----BoardResponse.java
    ```
    
    ### ② Lombok
    
    - `@Getter
    @NoArgsConstructor(access = PROTECTED)`
    - private 생성자에 `@Builder`
    
    ## 4. Entity
    
    ### ① BaseTimeEntity
    
    - 생성 일시, 수정 일시, 삭제 일시 속성이 필요한 경우 BaseTimeEntity를 상속 받아 구현한다.
    
    ### ② Lombok
    
    - @Setter를 붙이지 않는다.
    
    ## 5. 예외 처리
    
    ### ① GlobalExceptionRestAdvice
    
    - GlobalExceptionRestAdvice 에서 `ApplicationException`, `BindException`, `DataAccessException`, `RuntimeException` 을 처리한다.
    
    ### ② ApplicationException
    
    - Business logic 에서 발생하는 예외
    - 이유
        - RuntimeException은 여러 각기 다른 에러로 나뉩니다.
        - 모든 Custom Exception이 RuntimeException을 상속 받는다면, 서버, 혹은 DB 등 여러 문제로 인한 에러와   Business logic 에서 발생한 에러를 구분하기 어려울 것입니다.
        - 이를 방지하기 위해 Business logic 에서 발생할 Custom Exception은 ApplicationException을 상속 받도록 합니다.
    - ApplicationException 예시
        
        ```java
        @Getter
        public class ApplicationException extends RuntimeException {
        
            private final ErrorCode errorCode;
        
            protected ApplicationException(ErrorCode errorCode) {
                this.errorCode = errorCode;
            }
        
            protected ApplicationException(ErrorCode errorCode, String message) {
                super(message);
                this.errorCode = errorCode;
            }
        
            @Override
            public String getMessage() {
                if (super.getMessage() == null) {
                    return errorCode.getMessage();
                }
        
                return super.getMessage();
            }
        }
        ```
        
    - CustomException 예시
        
        ```java
        public class XXXXException extends ApplicationException {
        
            public NotCommentAuthorException() {
                super(ErrorCode.XXXX);
            }
        }
        ```
        
    
    ### ③ ErrorCode
    
    - 예외 메세지는 ErrorCode에 추가해서 사용
        
        ```java
        @Getter
        @RequiredArgsConstructor
        public enum ErrorCode {
        
        		// common
            COMMON_SYSTEM_ERROR("일시적인 오류가 발생했습니다. 잠시 후 다시 시도해주세요."),
            COMMON_INVALID_PARAMETER("요청한 값이 올바르지 않습니다."),
            COMMON_ENTITY_NOT_FOUND("존재하지 않는 엔티티입니다."),
            COMMON_ILLEGAL_STATUS("잘못된 상태값입니다."),
        
        		// board
        		BOARD_NO_EXIST("해당 id의 게시글이 없습니다."),
            CANNOT_SAVE_BOARD("게시글을 생성하는 도중 에러가 발생했습니다."),
            CANNOT_DELETE_BOARD("게시글을 삭제하는 도중 에러가 발생했습니다."),
        		...
        
        		// user
        		...
        		;
        
            private final String errorMsg;
        
            public String getErrorMsg(Object... arg) {
                return String.format(errorMsg, arg);
            }
        }
        ```