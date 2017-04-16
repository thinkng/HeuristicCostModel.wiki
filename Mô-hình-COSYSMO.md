COSYSMO (Constructive System Engineering Cost Model) là một mô hình tham số heuristic được phát triển để ước lượng chi phí xây dựng (tính bằng đơn vị Person Month - Tháng công) các hệ thống kỹ thuật phức hợp. Mô hình này cho phép ước lượng chi phí trên các khía cạnh như: 
* Số lượng Yêu cầu hệ thống (System requirements)
* Số lượng Giao tiếp (System interfaces)
* Số lượng Giải thuật riêng (System-specific algorithms)
* Số lượng Phương án vận hành (Operational Scenarios) 

Chỉ dẫn về cách hiểu và sử dụng đơn vị Tháng công có thể xem tại https://grants.nih.gov/grants/policy/person_months_faqs.htm

COSYSMO được lấy cảm hứng từ các ý tưởng của Rechtin trong cuốn sách Systems Architecting: Creating and Building Complex Systems (1991) mà ở đó, tác giả đề cập đến 3 vấn đề mà các kỹ sư hệ thống cần nắm rõ, cụ thể: 

_1. Hiểu rõ nền tảng kỹ thuật mà dựa trên đó, cấu trúc hệ thống được xây dựng_

_2. Kinh nghiệm và các đánh giá thực tế_

_3. Hiểu sâu những kết quả thử nghiệm liên quan_

![Mô hình COSYSMO](https://preview.ibb.co/dM7qbQ/heuristic_method.png)

Bộ công cụ COSYSMO bao gồm 4 mục cơ bản: i. Xây dựng mô hình; ii. Căn chỉnh mô hình; iii. Sử dụng mô hình; iv. Ước lượng chi phí. Bộ công cụ này đã được sử dụng bởi các tổ chức quân sự và hàng không tại Mỹ trong vài năm qua. 

COSYSMO được phát triển bởi MIT và có thể sử dụng online tại địa chỉ http://cosysmo.mit.edu/

Để tiến hành xây dựng mô hình COSYMO cho một dự án phức hợp, thì cần chú ý 4 chỉ dẫn sau:

_1. Những chuyên gia tham gia xây dựng cần đồng thuận rằng các phương pháp heuristic là đúng và có lợi_

_2. Các phương pháp heuristic phải ổn định (time-ỉnvariant)_

_3. Các phương pháp heuristic phải có tính khái quát, tức là có thể ứng dụng trong nhiều điều kiện vận hành_

_4. Giá trị của phương pháp heuristic phải có tính lặp lại_


