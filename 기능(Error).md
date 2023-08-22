# 🚫 기능(Error)

### 오류 메시지 표시
- 잘못된 페이지 접근 시 사용자에게 오류 메시지 표시 <br>
이전 페이지 이동 또는 로그인 페이지로 돌아가는 버튼 제공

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

---

### 🖼️ View
<details>
  <summary>Image</summary>
</details>





