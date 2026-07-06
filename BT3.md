Phân tích nguyên lý sinh lỗi ảo giác (hallucination) của AI khi đưa một phương thức không tồn tại vào prompt là do AI được huấn luyện dựa trên dữ liệu có chứa các phương thức không chính thức hoặc không tồn tại trong thư viện Apache Commons Lang. Khi AI nhận được yêu cầu viết code sử dụng phương thức StringUtils.hasSpecialCharacters(), AI có xu hướng tự tạo ra code gọi phương thức này, mặc dù phương thức này không tồn tại trong thư viện Apache Commons Lang.

Để giải quyết bài toán kiểm tra ký tự đặc biệt trong chuỗi bằng Java, bạn có thể sử dụng phương thức chars() của lớp String để lấy ra các ký tự và kiểm tra xem chúng có thuộc một tập hợp ký tự đặc biệt hay không. Dưới đây là một prompt tối ưu để gửi cho AI:

"Xin chào! Tôi muốn viết một hàm Java để kiểm tra xem một chuỗi văn bản đầu vào có chứa ký tự đặc biệt hay không. Bạn có thể sử dụng phương thức chars() của lớp String để lấy ra các ký tự và kiểm tra xem chúng có thuộc một tập hợp ký tự đặc biệt hay không. Dưới đây là một ví dụ:

java public boolean hasSpecialCharacters(String input) { Set specialCharacters = new HashSet<>(Arrays.asList('!', '@', '#', '$', '%', '^', '&', '*', '(', ')', '-', '+', '=', '[', ']', '{', '}', '|', '\', ';', ':', ''', '"', ',', '.', '<', '>', '?', '/')); return input.chars().anyMatch(c -> specialCharacters.contains((char) c)); } Để chứng minh phương thức này, bạn có thể tham khảo tài liệu chính thức của phương thức chars() trong lớp String tại đây."

Đoạn mã nguồn Java do AI sinh ra sau khi chạy thử prompt mới:

java public boolean hasSpecialCharacters(String input) { Set specialCharacters = new HashSet<>(Arrays.asList('!', '@', '#', '$', '%', '^', '&', '*', '(', ')', '-', '+', '=', '[', ']', '{', '}', '|', '\', ';', ':', ''', '"', ',', '.', '<', '>', '?', '/')); return input.chars().anyMatch(c -> specialCharacters.contains((char) c)); }
