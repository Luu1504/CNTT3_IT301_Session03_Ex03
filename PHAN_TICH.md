# Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay reverse_code("ABC")


| Lời gọi           | Gọi tiếp          | Giá trị trả về |
| ------------------- | ------------------- | ------------------ |
| reverse_code("ABC") | reverse\_code("BC") | trả về "ABC"     |
| reverse\_code("BC") | reverse\_code("C")  | trả về "BC"      |
| reverse\_code("C")  | reverse\_code("")   | trả về "C"       |
| reverse\_code("")   | Không              | trả về ""        |

Cách sửa phần ghép:

## 2. Chạy tay is_symmetric("7887")


| Lời gọi | Chuỗi | Ghi chú                                                                                  |
| --------- | ------ | ----------------------------------------------------------------------------------------- |
| 1         | "7887" | Ghi chú: len != 1 , ký tự đầu '7' == '7' , gọi tiếp is_symmetric("88")             |
| 2         | "88"   | Ghi chú: len != 1 , ký tự đầu '8' == '8' , gọi tiếp is_symmetric                  |
| 3         | ""     | Gây IndexError vì chuỗi rỗng vượt qua len(code) == 1 và lỗi khi truy cập code[0] |

## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm

Lý do "121" đúng: Độ dài 3 (số lẻ) sau khi cắt 2 đầu sẽ giảm còn độ dài 1 ("2"), chạm đúng điều kiện dừng len(code) == 1 và trả về True mà không bị rút về chuỗi rỗng

## 4. Cơ sở mới; kiểm tra với "", "11", "12"

Cách sửa: Đổi điều kiện dừng thành if len(code) <= 1: return True để bao phủ cả chuỗi rỗng và chuỗi 1 ký tự

Kiểm tra lại: - "": Độ dài 0 (<= 1) -> trả về True. - "11": '1' == '1' -> gọi tiếp is\_symmetric("") -> trả về True. - "12": '1' != '2' -> dừng ngay và trả về False.

## 5. Ba câu hỏi kiểm tra sau khi sửa

Cơ sở đúng chưa? Đúng ("" -> "" và len <= 1 -> True).

Phần ghép đúng chưa? Đúng (đảo đuôi rồi nối đầu vào cuối; hai đầu bằng nhau thì xét phần giữa).

Có tiến về cơ sở không? Có (mỗi bước giảm 1 hoặc 2 ký tự, luôn tiến về 0 hoặc 1).

## 6. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự

Mã dài k ký tự: reverse\_code gọi k + 1 lần; is\_symmetric gọi tối đa (k // 2) + 1 lần.

Mã dài 5.000 ký tự: Cả hai hàm đều báo lỗi tràn ngăn xếp do vượt quá giới hạn độ sâu đệ quy mặc định của Python (\~1.000 lần).
