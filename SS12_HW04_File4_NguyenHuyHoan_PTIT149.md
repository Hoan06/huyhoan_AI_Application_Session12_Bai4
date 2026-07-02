FILE 04: MÃ NGUỒN CLASS JUNIT TEST (Java)
Dưới đây là mã nguồn Unit Test viết bằng JUnit 5 phối hợp cùng Mockito Framework để kiểm thử tầng Logic nghiệp vụ (AccountServiceImpl) của bạn mà không cần chạy thật Database.

Java
package com.abcbank.ekyc.service;

import com.abcbank.ekyc.dto.AccountRequest;
import com.abcbank.ekyc.dto.AccountResponse;
import com.abcbank.ekyc.entity.AccountEntity;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.impl.AccountServiceImpl;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.Mockito;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.junit.jupiter.api.Assertions.\*;
import static org.mockito.ArgumentMatchers.any;

/\*\*

- Class Unit Test sử dụng JUnit 5 và Mockito để kiểm thử nghiệp vụ đăng ký eKYC.
  \*/
  @ExtendWith(MockitoExtension.class)
  public class AccountServiceTest {

      @Mock
      private AccountRepository accountRepository; // Giả lập tầng Repository

      @InjectMocks
      private AccountServiceImpl accountService; // Tiêm Mock vào đối tượng Service thực tế cần test

      private AccountRequest validRequest;

      @BeforeEach
      void setUp() {
          // Thiết lập dữ liệu mẫu hợp lệ trước mỗi ca test
          validRequest = new AccountRequest();
          validRequest.setFullName("Nguyen Van A");
          validRequest.setPhone("0912345678");
          validRequest.setEmail("vana@gmail.com");
          validRequest.setCitizenId("001096012345");
      }

      @Test
      @DisplayName("TC_POS_02: Đăng ký tài khoản thành công - Trả về trạng thái PENDING")
      void testRegisterAccount_Success() {
          // GIVEN: Giả lập database chưa tồn tại CCCD và SĐT này
          Mockito.when(accountRepository.existsByCitizenId(validRequest.getCitizenId())).thenReturn(false);
          Mockito.when(accountRepository.existsByPhone(validRequest.getPhone())).thenReturn(false);

          // Giả lập hành vi lưu vào DB thành công và trả ra Entity có ID
          AccountEntity mockSavedEntity = new AccountEntity();
          mockSavedEntity.setAccountId("mock-uuid-12345");
          mockSavedEntity.setAccountNumber("999123456789");
          mockSavedEntity.setStatus("PENDING");
          Mockito.when(accountRepository.save(any(AccountEntity.class))).thenReturn(mockSavedEntity);

          // WHEN: Thực hiện gọi hàm xử lý nghiệp vụ mở tài khoản
          AccountResponse response = accountService.registerAccount(validRequest);

          // THEN: Xác thực các kết quả đầu ra đúng mong đợi
          assertNotNull(response);
          assertEquals("mock-uuid-12345", response.getAccountId());
          assertTrue(response.getAccountNumber().startsWith("999"));
          assertEquals("PENDING", response.getStatus());

          // Kiểm tra xem hàm repo.save() đã thực sự được kích hoạt 1 lần hay chưa
          Mockito.verify(accountRepository, Mockito.times(1)).save(any(AccountEntity.class));
      }

      @Test
      @DisplayName("TC_NEG_05: Lỗi đăng ký thất bại do trùng số định danh CCCD")
      void testRegisterAccount_DuplicateCitizenId() {
          // GIVEN: Giả lập tình huống CCCD đã bị trùng lặp trong hệ thống ngân hàng
          Mockito.when(accountRepository.existsByCitizenId(validRequest.getCitizenId())).thenReturn(true);

          // WHEN & THEN: Thực thi và kiểm tra xem hệ thống có chủ động ném ra Exception hay không
          RuntimeException exception = assertThrows(RuntimeException.class, () -> {
              accountService.registerAccount(validRequest);
          });

          // Kiểm tra thông điệp báo lỗi trả về cho client
          assertEquals("Số CCCD này đã được sử dụng để mở tài khoản tại ABC Bank.", exception.getMessage());

          // Đảm bảo hệ thống dừng ngay lập tức và KHÔNG gọi lệnh save dữ liệu vào DB
          Mockito.verify(accountRepository, Mockito.never()).save(any(AccountEntity.class));
      }

      @Test
      @DisplayName("TC_NEG_06: Lỗi đăng ký thất bại do trùng số điện thoại liên lạc")
      void testRegisterAccount_DuplicatePhone() {
          // GIVEN: Số định danh chưa trùng nhưng Số điện thoại bị trùng
          Mockito.when(accountRepository.existsByCitizenId(validRequest.getCitizenId())).thenReturn(false);
          Mockito.when(accountRepository.existsByPhone(validRequest.getPhone())).thenReturn(true);

          // WHEN & THEN: Kiểm tra Exception được ném ra đúng kịch bản
          RuntimeException exception = assertThrows(RuntimeException.class, () -> {
              accountService.registerAccount(validRequest);
          });

          assertEquals("Số điện thoại này đã gắn liền với một tài khoản khác.", exception.getMessage());
          Mockito.verify(accountRepository, Mockito.never()).save(any(AccountEntity.class));
      }

  }
