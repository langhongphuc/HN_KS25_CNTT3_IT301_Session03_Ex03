# Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay reverse_code("ABC")

|        Lời gọi      |       Gọi tiếp      |     Giá trị trả về     |
|---------------------|---------------------|------------------------|
| reverse_code("ABC") | reverse_code("BC")  | A + reverse_code("BC") |
| reverse_code("BC")  | reverse_code("C")   | B + reverse_code("C")  |
| reverse_code("C")   | reverse_code("")    | C + reverse_code("")   |
| reverse_code("")    | Khum gọi tiếp       | reverse_code("")       |

Cách sửa phần ghép: reverse_code(code[1:]) + code[0]

## 2. Chạy tay is_symmetric("7887")

| Lời gọi |  Chuỗi |                      Ghi chú                         |
|---------|--------|------------------------------------------------------|
|    1    | "7887" | So sánh số "7" ở đầu và số "7" ở cuối thì giống nhau |
|    2    | "88"   | So sánh số "8" ở đầu và số "8" ở cuối thì giống nhau |
|    3    | ""     | Theo code cũ thì không có mã rỗng nên sẽ bị sai      |

## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm
- Vì sao "121" vẫn đúng: Vì bước đầu so sánh 2 số 1 thì giống nhau, còn lại số 2 thì độ dài của nó bằng 1 nên đối 
  xứng => chuỗi này đối xứng.

- Mã độ dài lẻ thử thêm: Ví dụ thử với chuỗi "123", bước đầu so sánh số 1 và số 3 thấy khác nhau nên sẽ trả về sai.

## 4. Cơ sở mới; kiểm tra với "", "11", "12"
- Cơ sở mới: Sửa len(code) == 1 thành len(code) <= 1.
- Kiểm tra với "": đây là chuỗi rỗng, có độ dài bằng 0 nên là chuỗi đối xứng
- Kiểm tra với "11": Bước đầu so sánh 2 số 1 thấy giống nhau nên đúng, tiếp theo còn lại chuỗi rỗng nên cũng đối 
  xứng.
- Kiểm tra với "11": Bước đầu so sánh số 1 và số 2 thấy không giống nhau nên trả về kết quả sai.

## 5. Ba câu hỏi kiểm tra sau khi sửa
Hàm reverse_code(code)
1. Trường hợp cơ sở có trả lời đúng không? Có. Khi code == "", hàm trả về "", là chuỗi đảo của chuỗi rỗng.
2. Ghép kết quả bài toán nhỏ hơn có đúng không? Có. Đảo code[1:] rồi ghép code[0] vào cuối sẽ tạo đúng chuỗi đảo của code.
3. Mỗi lần gọi có tiến về cơ sở không? Có. code[1:] ngắn hơn chuỗi ban đầu một ký tự; cuối cùng đạt chuỗi rỗng.

Hàm is_symmetric(code)
1. Trường hợp cơ sở có trả lời đúng không? Có. len(code) <= 1 bao phủ chuỗi rỗng và chuỗi một ký tự; cả hai đều đối xứng.
2. Xử lý kết quả bài toán nhỏ hơn có đúng không? Có. Nếu hai ký tự ngoài cùng khác nhau thì chắc chắn không đối xứng; nếu giống nhau thì chỉ cần kiểm tra phần giữa code[1:-1].
3. Mỗi lần gọi có tiến về cơ sở không? Có. Mỗi lần gọi bỏ hai ký tự ngoài cùng, nên độ dài giảm 2 và cuối cùng còn 1 hoặc 0 ký tự.

## 6. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự
Hàm reverse_code
- Mỗi lời gọi đệ quy giảm độ dài đi 1.
- Số lời gọi đệ quy để đến cơ sở là k.
- Tính cả lời gọi ban đầu và lời gọi cơ sở: k + 1 lời gọi.
Với k = 5.000: có 5.001 lời gọi tính cả cơ sở.

Hàm is_symmetric
Trong trường hợp phải kiểm tra hết (mã đối xứng):
- Mỗi lời gọi đệ quy giảm độ dài đi 2.
- Số lần gọi đệ quy là floor(k/2).
- Tính cả lời gọi ban đầu và lời gọi cơ sở: floor(k/2) + 1 lời gọi.
Với k = 5.000: có 2.501 lời gọi tính cả cơ sở.