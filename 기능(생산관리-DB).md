# 🗃️ 기능(생산관리 DB)


### 생산 관리 관련 데이터 베이스 저장
- 가동 중지 원인 -> 관리자가 생산을 중지 시킨 원인을 DB에 저장 <br>
- 도달률 -> 가동을 중지 시켰을 때 당시 도달률 저장 <br>
- 관리자 이름 -> 담당 관리자 저장 <br>
- 가동 시간 -> 현재까지의 가동 시간을 저장 <br>
- 작동 중지 시간 -> 가동 중지를 눌렀을 때 시각을 저장


---

### 🛠️ React code  
<details>
  <summary>ProductionManagement.jsx</summary>

```jsx
import React from 'react';
import Box from '@mui/material/Box';
import { DataGrid } from '@mui/x-data-grid';
import useOperationStopList from '../hooks/useOperationStopList';  
import { createTheme, ThemeProvider } from '@mui/material/styles';

const customTheme = createTheme({
  components: {
    MuiDataGrid: {
      styleOverrides: {
        root: {
          '& .MuiDataGrid-columnHeaderTitle': {
            color: 'white',  // 컬럼 헤더의 글자색 변경
          },
          '& .MuiDataGrid-footerContainer': {
            color: 'white',
          },
          '& .MuiIconButton-root': {
            color: 'white',
          }   
        },
      },
    },
  },
});

function ProductionManagement( { fieldWidths = {}, boxDimensions = { height: '650px', width: '100%' }} ) {
  const {user, opTime, stopTime, stopReason, rate}= useOperationStopList();

  const columns = [
    { 
      field: 'user', 
      headerName: '관리자', 
      width: fieldWidths.user || 280,
      type: 'string',
      renderCell: (params) => <span style={{ color: 'white' }}>{params.value}</span>
    },
    { 
      field: 'opTime', 
      headerName: '가동시간', 
      type: 'string', 
      width: fieldWidths.opTime || 280,
      renderCell: (params) => <span style={{ color: 'white' }}>{params.formattedValue}</span>
    },
    { 
      field: 'stopTime', 
      headerName: '작동중지시간', 
      type: 'string', 
      width: fieldWidths.stopTime || 300,
      renderCell: (params) => <span style={{ color: 'white' }}>{params.formattedValue}</span>
    },
    { 
      field: 'stopReason', 
      headerName: '작동중지원인', 
      type: 'string', 
      width: fieldWidths.stopReason || 200,
      renderCell: (params) => <span style={{ color: 'white' }}>{params.formattedValue}</span>
    },
    { 
      field: 'rate', 
      headerName: '도달률', 
      type: 'Number', 
      width: fieldWidths.rate || 100,
      renderCell: (params) => <span style={{ color: 'white' }}>{params.value}</span> 
    }
  ];

  const rows = user.map((userItem, index) => ({
    id: index,
    user: userItem,
    opTime: opTime[index],
    stopTime: stopTime[index],
    stopReason: stopReason[index],
    rate: rate[index],
  }));

  console.log("stop list rows:", rows)
  return (
    <ThemeProvider theme={customTheme}>
      <Box sx={{ 
              // height: '100%',
              // height: '650px', //스크롤 바 설정으로 높이 고정
              // width: '100%', 
              height: boxDimensions.height,
              width: boxDimensions.width, 
              backgroundColor: 'white',
              border: '2px solid white',
              borderRadius: '4px',
              backgroundColor: 'rgba(255, 255, 255, 0.1)', 
              backdropFilter: 'blur(8px)' 
            }}>
        <DataGrid
          rows={rows}
          columns={columns}
          pagination={false}
  
          pageSizeOptions={[5]}
          checkboxSelection
          disableRowSelectionOnClick
        />
      </Box>
    </ThemeProvider>
  );
}

export default ProductionManagement;

```
</details>


### 🛠️ Backend code 
<details>
  <summary>Entity(OperationStop)</summary>
<pre>
<code>
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Entity
@Table(name = "oprationstop")
public class OperationStop {
    @Id
    @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd HH:mm:ss")
    private Timestamp operationStopTime;
    @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "HH:MM:SS")
    private Time operationTime;
    private String userName;
    private String reason;
    private double nowRate;
}
</code>
</pre>
</details>

<details>
  <summary>Controller(OperationStopController)</summary>
<pre>
<code>
@RestController
@RequiredArgsConstructor
@RequestMapping("/operationstop")
public class OperationStopController {

    private final OperationStopService operationStopService;
    @GetMapping("/totallist")
    public ResponseEntity<List<OperationStop>> getAllOperationStops() {
        return ResponseEntity.ok(operationStopService.findAllOperationStop());
    }
}

</code>
</pre>
</details>

<details>
  <summary>Service(OperationStopService)</summary>
<pre>
<code>
@Service
@RequiredArgsConstructor
public class OperationStopService {

    private final OperationStopRepository operationStopRepository;

    public List<OperationStop> findAllOperationStop() {
        return operationStopRepository.findAll();
    }
}
</code>
</pre>
</details>

<details>
  <summary>Repository(OperationStopRepository)</summary>
<pre>
<code>
@EnableJpaRepositories
@Repository
public interface OperationStopRepository extends JpaRepository<OperationStop, Timestamp> {

}

</code>
</pre>
</details>

---

### 🖼️ View
<details>
  <summary>production management Image</summary>
<img alt="" src="https://github.com/KEB-SmartFactory-Project-Group3/SmartFactory-Project/blob/image/Image/Management/production%20management.jpg">
</details>

