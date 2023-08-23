# 🚫 기능(Error)

### 오류 메시지 표시
- 잘못된 페이지 접근 시 사용자에게 오류 메시지 표시 <br>
이전 페이지 이동 또는 로그인 페이지로 돌아가는 버튼 제공
- 서버는 관리자등록(register)시 DB에 중복되는 id(Primary Key)가 존재하는 지 확인 후 <br>
중복이 존재하다면 HTTP 상태코드 409 Conflict 에러 반환
- 잘못된 형식의 응답, 요청이 들어오면 HTTP 상태코드 400 BAD_REQUEST 에러 반환
---

### 🛠️ React code  
<details>
  <summary>ErrorPage.jsx</summary>

```jsx
import React from 'react';
import Box from '@mui/material/Box';
import Stack from '@mui/material/Stack';
import Button from '@mui/material/Button';
import { useNavigate } from 'react-router-dom'; 

function ErrorPage() {
  const navigate = useNavigate(); 

  function redirectLogin() {
    navigate("/"); 
  }

  return (
    <Box
      sx={{
        display: 'flex',
        flexDirection: 'column',
        alignItems: 'center',
        justifyContent: 'center',
        height: '50vh',
      }}
    >
      <div className="Errorpage">
        <div>
          <h1 style={{ textAlign: 'center', marginBottom: '1rem' }}>Not found</h1>
          <h3 style={{ textAlign: 'center', marginBottom: '2rem' }}>주소가 잘못되었습니다. 다시 확인해주세요.</h3>
          <Stack spacing={2} direction="row" alignItems="center">
            <Button variant="outlined" sx={{ width: '120px' }} onClick={() => navigate(-1)}>뒤로가기</Button>
            <Button variant="outlined" sx={{ width: '180px' }} onClick={redirectLogin}>로그인 화면으로 이동</Button>
          </Stack>
        </div>
      </div>
    </Box>
  )
}

export default ErrorPage;


```
</details>

### 🛠️ Backend code  
<details>
  <summary>ExceptionHandlerController</summary>
<pre>
<code>
@RestControllerAdvice
public class ExceptionHandlerController {

    @ExceptionHandler(DuplicateIdException.class)
    public ResponseEntity<ErrorResponse> handleDuplicateIdException(DuplicateIdException e) {
        ErrorResponse errorResponse = new ErrorResponse(e.getMessage());
        return ResponseEntity.status(HttpStatus.CONFLICT).body(errorResponse);
    }

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<ErrorResponse> handleIllegalArgumentException(IllegalArgumentException e) {
        ErrorResponse errorResponse = new ErrorResponse(e.getMessage());
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(errorResponse);
    }
}
</code>
</pre>
</details>

<details>
  <summary>ErrorResponse</summary>
<pre>
<code>
@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class ErrorResponse {
    private String message;
}
</code>
</pre>
</details>

<details>
  <summary>DuplicateIdException</summary>
<pre>
<code>
public class DuplicateIdException extends Throwable {
    public DuplicateIdException(String message) {
        super(message);
    }
}
</code>
</pre>
</details>

---

### 🖼️ View
<details>
  <summary>Error page Image</summary>
<img alt="" src="https://github.com/KEB-SmartFactory-Project-Group3/SmartFactory-Project/blob/image/Image/Error/error-page.png">
</details>





