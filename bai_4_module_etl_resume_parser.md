# Bài 4: Module ETL Resume Parser (Rikkei Academy HR)

## 1. Sơ đồ ASCII luồng dữ liệu ETL

```text
[Văn bản CV thô]
      │
      ▼
+-----------------------+
|  EXTRACT & TRANSFORM  | (Bên ngoài @Transactional)
|  (Spring AI / LLM)    | --> Mất 10 - 20 giây. Xử lý nặng.
|  BeanOutputConverter  | --> Map chuỗi JSON thành Record [CandidateExtraction]
+-----------------------+
      │
      ▼ [Dữ liệu: CandidateExtraction]
+-----------------------+
|       VALIDATION      | --> Rule: Tên không rỗng, Email hợp lệ, Kinh nghiệm >= 0.
|  (Business Logic)     |
+-----------------------+
      │
      ▼ [Dữ liệu đã chuẩn hóa]
+-----------------------+
|         LOAD          | (Bên trong @Transactional)
| (Spring Data JPA)     | --> Mở kết nối Database. Chuyển Record -> @Entity Candidate
|  CandidateRepository  | --> Lưu vào Database (Mất < 50ms)
+-----------------------+
      │
      ▼
[LƯU THÀNH CÔNG VÀO DB]
```

## 2. Phân tích Trade-off khi kết hợp @Transactional với LLM Call
*   **Nhược điểm (Thảm họa hệ thống):** Khi bước vào method `@Transactional`, Spring lập tức lấy 1 Connection từ Connection Pool (vd: HikariCP). Nếu gọi API LLM ở bên trong, mất khoảng 15-20 giây. Trong 20 giây đó, Connection bị "treo" chờ mạng. Dẫn đến rủi ro cạn kiệt Connection Pool rất cao khi có nhiều người sử dụng đồng thời.
*   **Giải pháp (Best Practice):** Gọi API LLM **BÊN NGOÀI** transaction (Extract & Transform). Chỉ mở `@Transactional` ở bước LOAD (Lưu DB). Bằng cách này, Connection Database chỉ bị chiếm dụng vài mili-giây để INSERT.

## 3. Mã nguồn Java Hoàn Chỉnh

```java
import jakarta.persistence.*;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.ai.chat.model.ChatModel;
import java.util.List;
import java.util.regex.Pattern;

// 1. DTO Record
public record CandidateExtraction(
    String fullName,
    String phone,
    String email,
    List<String> skills,
    int yearsExperience
) {}

// 2. Entity
@Entity
public class Candidate {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String fullName;
    private String phone;
    private String email;
    @ElementCollection
    private List<String> skills;
    private int yearsExperience;

    // Getters, Setters
    public void setFullName(String fullName) { this.fullName = fullName; }
    public void setPhone(String phone) { this.phone = phone; }
    public void setEmail(String email) { this.email = email; }
    public void setSkills(List<String> skills) { this.skills = skills; }
    public void setYearsExperience(int yearsExperience) { this.yearsExperience = yearsExperience; }
}

// 3. Repository
public interface CandidateRepository extends JpaRepository<Candidate, Long> {}

// 4. Service
@Service
public class CandidateETLService {

    private final ChatModel chatModel;
    private final CandidateRepository repository;
    private final Pattern EMAIL_PATTERN = Pattern.compile("^[A-Za-z0-9+_.-]+@(.+)$");

    public CandidateETLService(ChatModel chatModel, CandidateRepository repository) {
        this.chatModel = chatModel;
        this.repository = repository;
    }

    // KHÔNG đặt @Transactional ở đây để tránh giam giữ Connection
    public Candidate processResume(String resumeText) {
        // EXTRACT & TRANSFORM
        CandidateExtraction extraction = extractFromLLM(resumeText); 

        // VALIDATION
        if (extraction.fullName() == null || extraction.fullName().trim().isEmpty()) {
            throw new IllegalArgumentException("Validation Fail: Tên ứng viên không được trống.");
        }
        if (extraction.email() == null || !EMAIL_PATTERN.matcher(extraction.email()).matches()) {
            throw new IllegalArgumentException("Validation Fail: Email không hợp lệ.");
        }
        if (extraction.yearsExperience() < 0) {
            throw new IllegalArgumentException("Validation Fail: Năm kinh nghiệm phải >= 0.");
        }

        // LOAD
        return saveToDatabase(extraction);
    }

    @Transactional
    protected Candidate saveToDatabase(CandidateExtraction data) {
        Candidate entity = new Candidate();
        entity.setFullName(data.fullName());
        entity.setEmail(data.email());
        entity.setPhone(data.phone());
        entity.setSkills(data.skills());
        entity.setYearsExperience(data.yearsExperience());
        return repository.save(entity);
    }

    private CandidateExtraction extractFromLLM(String text) {
        // Mock gọi AI
        return new CandidateExtraction("Nguyễn Văn A", "0123456789", "a.nguyen@gmail.com", List.of("Java", "Spring"), 3);
    }
}
```
