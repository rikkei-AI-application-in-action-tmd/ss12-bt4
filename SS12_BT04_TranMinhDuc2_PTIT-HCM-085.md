# BÀI TẬP 04: Sinh Test Case và dữ liệu kiểm thử tự động (Mock Data)

## 1. Prompt

**User:**
Dựa vào mã nguồn Spring Boot ở Bài 03, hãy đóng vai là một QA Engineer kiêm Automation Tester. Thực hiện các yêu cầu sau:

1. **Sinh Test Case:** Phân tích các trường đầu vào (fullName, email, phone, citizenId) và lập một bảng danh sách Test Case kiểm thử API `/api/v1/accounts/register`. Bảng phải bao gồm:
   - Positive Test Case (Các trường hợp hợp lệ).
   - Negative Test Case (Các trường hợp lỗi: để trống, sai định dạng, trùng lặp...).
   - Boundary Test Case (Các trường hợp biên: độ dài tối đa/tối thiểu).

2. **Sinh Dữ liệu kiểm thử (Mock Data):** Sinh ra một đoạn dữ liệu CSV giả lập chứa 50 dòng (Mockup data) thông tin khách hàng ngẫu nhiên nhưng phải khớp với định dạng Việt Nam (tên VN, đầu số điện thoại VN 03, 05, 07, 08, 09, độ dài CCCD 12 số). 

3. **Sinh mã Unit Test:** Dựa vào code Service/Controller, viết các class JUnit 5 sử dụng Mockito để test luồng Đăng ký tài khoản (Tập trung vào lớp Service: `AccountServiceImplTest`).

---

## 2. Kết quả phân tích (AI Response)

**AI:**
Dưới đây là tài liệu kiểm thử chi tiết bao gồm Bảng Test Case, Mock Data CSV và mã nguồn JUnit Test sử dụng Mockito.

### 1. Bảng Test Case

| Test Case ID | Loại (Type) | Mô tả (Description) | Dữ liệu đầu vào (Input) | Kết quả mong đợi (Expected Output) |
|--------------|-------------|---------------------|-------------------------|------------------------------------|
| **TC_POS_01** | Positive | Đăng ký thành công với thông tin hợp lệ | fullName: Nguyễn Văn A<br>phone: 0912345678<br>email: a@gmail.com<br>citizenId: 001201012345 | HTTP 201 Created, trả về accountId và accountNumber mới. |
| **TC_NEG_01** | Negative | Đăng ký thất bại do thiếu fullName | fullName: null hoặc rỗng | HTTP 400 Bad Request, message: "Họ và tên không được để trống". |
| **TC_NEG_02** | Negative | Đăng ký thất bại do số điện thoại sai định dạng | phone: 012345678 (thiếu số) hoặc 0299999999 (đầu số sai) | HTTP 400 Bad Request, message: "Số điện thoại không hợp lệ". |
| **TC_NEG_03** | Negative | Đăng ký thất bại do email sai định dạng | email: a@.com | HTTP 400 Bad Request, message: "Email không đúng định dạng". |
| **TC_NEG_04** | Negative | Đăng ký thất bại do trùng SĐT | phone: 0912345678 (đã tồn tại trong DB) | HTTP 400 Bad Request, message: "Số điện thoại đã được đăng ký." |
| **TC_NEG_05** | Negative | Đăng ký thất bại do trùng CCCD | citizenId: 001201012345 (đã tồn tại trong DB) | HTTP 400 Bad Request, message: "CCCD đã được đăng ký." |
| **TC_BND_01** | Boundary | Đăng ký thất bại do CCCD quá ngắn (11 số) | citizenId: 00120101234 | HTTP 400 Bad Request, message: "Số CCCD phải bao gồm đúng 12 chữ số". |
| **TC_BND_02** | Boundary | Đăng ký thất bại do CCCD quá dài (13 số) | citizenId: 0012010123456 | HTTP 400 Bad Request, message: "Số CCCD phải bao gồm đúng 12 chữ số". |

### 2. Mock Data CSV (50 dòng)

Dưới đây là 50 mẫu dữ liệu giả lập dành cho kiểm thử (bạn có thể lưu thành file `mock_customers.csv`).

```csv
fullName,phone,email,citizenId
Trần Văn An,0912345001,tranvanan01@gmail.com,001201012001
Nguyễn Thị Bích,0987654002,nguyenthibich02@yahoo.com,079198012002
Lê Hoàng Long,0333444003,lehoanglong03@outlook.com,001203012003
Phạm Thu Hà,0521122004,phamthuha04@gmail.com,048197012004
Hoàng Ngọc Hải,0709888005,hoangngochai05@gmail.com,079192012005
Vũ Đức Mạnh,0899777006,vuducmanh06@gmail.com,001205012006
Đặng Mai Phương,0945666007,dangmaiphuong07@gmail.com,048190012007
Bùi Tấn Phát,0388555008,buitanphat08@gmail.com,001200012008
Đỗ Quỳnh Như,0966444009,doquynhnhu09@gmail.com,079195012009
Hồ Quang Hiếu,0911333010,hoquanghieu10@gmail.com,048196012010
Ngô Thị Trang,0888222011,ngothitrang11@gmail.com,001202012011
Dương Bảo Lâm,0777111012,duongbaolam12@gmail.com,079194012012
Lý Nhã Kỳ,0566000013,lynhaky13@gmail.com,048191012013
Vương Anh Tú,0355999014,vuonganhtu14@gmail.com,001204012014
Trịnh Công Sơn,0922888015,trinhcongson15@gmail.com,079199012015
Đinh Phương Trình,0933777016,dinhphuongtrinh16@gmail.com,048189012016
Đoàn Minh Quân,0900666017,doanminhquan17@gmail.com,001206012017
Lâm Chi Khanh,0866555018,lamchikhanh18@gmail.com,079197012018
Tôn Thất Hiệp,0788444019,tonthathiep19@gmail.com,048193012019
Phan Đình Phùng,0588333020,phandinhphung20@gmail.com,001207012020
Châu Khải Phong,0399222021,chaukhaiphong21@gmail.com,079192012021
Thái Trân,0977111022,thaitran22@gmail.com,048188012022
Tống Gia Hân,0919000023,tonggiahan23@gmail.com,001208012023
Từ Thiếu Hoa,0833999024,tuthieuhoa24@gmail.com,079196012024
La Thăng,0766888025,lathang25@gmail.com,048194012025
Hà Anh Tuấn,0599777026,haanhtuan26@gmail.com,001209012026
Mạc Văn Khoa,0322666027,macvankhoa27@gmail.com,079190012027
Chu Đăng Khoa,0944555028,chudangkhoa28@gmail.com,048191012028
Khổng Tú Quỳnh,0901444029,khongtuquynh29@gmail.com,001210012029
Cát Phượng,0855333030,catphuong30@gmail.com,079193012030
Lư Hoàng Gia Bảo,0799222031,luhoanggiabao31@gmail.com,048195012031
Bạch Công Khanh,0555111032,bachcongkhanh32@gmail.com,001211012032
Quách Ngọc Tuyên,0344000033,quachngoctuyen33@gmail.com,079189012033
Cao Thái Sơn,0913999034,caothaison34@gmail.com,048187012034
Thạch Kim Tuấn,0988888035,thachkimtuan35@gmail.com,001212012035
Vi Văn Thái,0844777036,vivanthai36@gmail.com,079198012036
Phó Đức Chính,0700666037,phoducchinh37@gmail.com,048190012037
Tạ Quang Bửu,0522555038,taquangbuu38@gmail.com,001213012038
Khưu Chí Kiên,0377444039,khuuchikien39@gmail.com,079191012039
Nghiêm Xuân Tú,0939333040,nghiemxuantu40@gmail.com,048192012040
Tào Tháo,0961222041,taothao41@gmail.com,001214012041
Tư Mã Ý,0822111042,tumay42@gmail.com,079195012042
Gia Cát Lượng,0771000043,giacatluong43@gmail.com,048189012043
Lưu Bị,0562999044,luubi44@gmail.com,001215012044
Quan Vũ,0331888045,quanvu45@gmail.com,079194012045
Trương Phi,0916777046,truongphi46@gmail.com,048196012046
Triệu Vân,0981666047,trieuvan47@gmail.com,001216012047
Hoàng Trung,0891555048,hoangtrung48@gmail.com,079193012048
Mã Siêu,0781444049,masieu49@gmail.com,048197012049
Ngụy Diên,0581333050,nguydien50@gmail.com,001217012050
```

### 3. JUnit Test Code (Mocking với Mockito)

```java
package com.abcbank.ekyc.service;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.entity.CustomerAccount;
import com.abcbank.ekyc.repository.CustomerAccountRepository;
import com.abcbank.ekyc.service.impl.AccountServiceImpl;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
public class AccountServiceImplTest {

    @Mock
    private CustomerAccountRepository repository;

    @InjectMocks
    private AccountServiceImpl accountService;

    private AccountRegistrationRequest validRequest;

    @BeforeEach
    void setUp() {
        // Chuẩn bị dữ liệu đầu vào hợp lệ
        validRequest = new AccountRegistrationRequest();
        validRequest.setFullName("Nguyễn Văn A");
        validRequest.setPhone("0912345678");
        validRequest.setEmail("a@gmail.com");
        validRequest.setCitizenId("001201012345");
    }

    @Test
    void testRegisterAccount_Success() {
        // Arrange: Giả lập repository trả về false cho check duplicate
        when(repository.existsByCitizenId(anyString())).thenReturn(false);
        when(repository.existsByPhone(anyString())).thenReturn(false);

        // Giả lập đối tượng Account sau khi save thành công
        CustomerAccount savedAccount = new CustomerAccount();
        savedAccount.setId(1L);
        savedAccount.setAccountNumber("1234567890");
        savedAccount.setStatus("ACTIVE");

        when(repository.save(any(CustomerAccount.class))).thenReturn(savedAccount);

        // Act: Thực thi method
        AccountRegistrationResponse response = accountService.registerAccount(validRequest);

        // Assert: Xác minh kết quả
        assertNotNull(response);
        assertEquals(1L, response.getAccountId());
        assertEquals("1234567890", response.getAccountNumber());
        assertEquals("ACTIVE", response.getStatus());

        // Xác minh phương thức save được gọi đúng 1 lần
        verify(repository, times(1)).save(any(CustomerAccount.class));
    }

    @Test
    void testRegisterAccount_Fail_DuplicateCitizenId() {
        // Arrange: Giả lập trùng lặp CCCD
        when(repository.existsByCitizenId(validRequest.getCitizenId())).thenReturn(true);

        // Act & Assert: Xác minh ném ra ngoại lệ IllegalArgumentException
        IllegalArgumentException exception = assertThrows(IllegalArgumentException.class, () -> {
            accountService.registerAccount(validRequest);
        });

        assertEquals("CCCD đã được đăng ký.", exception.getMessage());
        
        // Xác minh method save() KHÔNG bao giờ được gọi
        verify(repository, never()).save(any(CustomerAccount.class));
    }

    @Test
    void testRegisterAccount_Fail_DuplicatePhone() {
        // Arrange: Giả lập trùng lặp số điện thoại
        when(repository.existsByCitizenId(validRequest.getCitizenId())).thenReturn(false);
        when(repository.existsByPhone(validRequest.getPhone())).thenReturn(true);

        // Act & Assert
        IllegalArgumentException exception = assertThrows(IllegalArgumentException.class, () -> {
            accountService.registerAccount(validRequest);
        });

        assertEquals("Số điện thoại đã được đăng ký.", exception.getMessage());
        verify(repository, never()).save(any(CustomerAccount.class));
    }
}
```
