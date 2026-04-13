1. Việc lặp lại đoạn code model.addAttribute("categories", ...) ở cả 3 hàm GET đang vi phạm nguyên tắc DRY
2. Nếu dự án mở rộng ra 20 trang hoặc nhiều hơn, việc lặp lại code này sẽ gây ra các rủi ro nghiêm trọng:
   Khó cập nhật: Nếu muốn thêm món ăn phải đi sửa thủ công ở 20 chỗ khác nhau
   Dễ sai sót
   Code phình to