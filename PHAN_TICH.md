# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ

## 1. `brute` với bộ 2

Bộ 2 có `prices = [480]`, `budget = 960`. Ở mã cũ, vòng ngoài chạy với `i = 0`. Vòng trong dùng `range(i, len(prices))`, nên chạy với `j = 0`. Phép tính là `prices[0] + prices[0] = 480 + 480 = 960`, vì vậy `brute` trả `(0, 0)`. Đây là kết quả sai vì chỉ có một dịch vụ nhưng đã dùng nó hai lần.

Dòng sai là `for j in range(i, len(prices))`. Phải bắt đầu vòng trong từ `i + 1`, để luôn có `i < j`. Bộ 2 thực tế không có hai dịch vụ khác nhau ghép thành 960, nên kết quả đúng là `None`.

Bản đối chiếu sai nguy hiểm hơn hàm cần kiểm tra sai vì nó là tiêu chuẩn dùng để kết luận các hàm khác đúng hay sai. Nếu tiêu chuẩn sai, hàm đúng có thể bị loại và hàm sai có thể được chấp nhận; nhóm sẽ đưa ra quyết định tối ưu hóa dựa trên kết quả kiểm thử không đáng tin cậy.

## 2. Bộ 5: hai cặp đúng

Với `prices = [400, 100, 500, 200]`, `budget = 600`, `brute` sau khi sửa trả cặp đầu tiên theo thứ tự duyệt là `(0, 3)`, vì `400 + 200 = 600`. `find_hash` trả `(1, 2)`, vì `100 + 500 = 600`.

Cả hai kết quả đều đúng: chỉ số đầu nhỏ hơn chỉ số sau, cả hai chỉ số đều nằm trong list, và tổng hai giá bằng 600. Dòng sai của `is_valid` cũ là `return result == brute(prices, budget)`. So sánh bằng này bắt buộc hai hàm phải trả cùng một cặp, trong khi bài toán cho phép nhiều đáp án hợp lệ.

## 3. Ba điều kiện của một cặp hợp lệ

Một kết quả phải là cặp gồm hai chỉ số nguyên, thỏa mãn ba điều kiện sau:

| Điều kiện | Kết quả sai bị loại (ví dụ) |
|---|---|
| Chỉ số thứ nhất phải nằm trong list: `0 <= i < len(prices)`. | Với `[300, 300]`, cặp `(-1, 1)` dùng chỉ số âm, không phải vị trí hợp lệ. |
| Chỉ số thứ hai phải đứng sau chỉ số thứ nhất và vẫn nằm trong list: `i < j < len(prices)`. | `(3, 0)` có thứ tự ngược; `(0, 0)` dùng cùng một dịch vụ hai lần; `(0, 4)` vượt quá cuối list bốn phần tử. |
| Tổng hai giá tại hai vị trí phải bằng voucher: `prices[i] + prices[j] == budget`. | Với `[400, 100, 500, 200]`, ngân sách 600, cặp `(0, 1)` có tổng 500 nên không hợp lệ. |

Trong code, kết quả còn được kiểm tra phải có đúng hai phần tử và hai chỉ số phải là số nguyên, trước khi truy cập list.

## 4. Trường hợp không có cặp

`is_valid` phải gọi `brute` để biết chắc bài toán có đáp án hay không. Nếu `brute` trả `None`, đáp án đúng duy nhất là `None`; nếu `brute` tìm được một cặp, kết quả `None` của hàm đang kiểm tra là sai. Không thể chỉ nhìn kết quả của hàm mới để xác định điều này, vì chính hàm mới đang được kiểm tra.

Nếu hàm cần kiểm tra trả `(0, 1)` cho list rỗng, `brute` trả `None`, nên `is_valid` đi vào nhánh `if expected is None` và trả `result is None`, tức `False`. Nhờ vậy cặp chỉ số không tồn tại bị bắt mà không truy cập phần tử ngoài list.

## 5. `adjacent_only` sau khi sửa

`adjacent_only` qua bộ 4 vì trong `[150, 320, 480, 250, 600, 410]`, hai giá đứng kề ở vị trí 2 và 3 có tổng `480 + 250 = 730`. Nó trả một cặp hợp lệ.

Nó qua bộ 5 vì `[400, 100, 500, 200]` có hai cặp đúng. Dù `adjacent_only` không tìm thấy cặp `(0, 3)`, nó tìm được cặp kề `(1, 2)` với `100 + 500 = 600`, nên kết quả vẫn hợp lệ. Bộ đối chiếu không yêu cầu phải trả cùng cặp với `brute`.

Ở bộ 6, `[100, 500, 300, 400]` có cặp đúng `(0, 3)` với tổng 500, nhưng hai giá này không đứng cạnh nhau. `adjacent_only` trả `None` nên bị báo sai ở bộ 6. Nếu bỏ bộ 6, `adjacent_only` sẽ đạt cả năm bộ còn lại; bộ dữ liệu khi đó không phát hiện được lỗi chỉ xét các phần tử kề nhau và có thể khiến nhóm kết luận nhầm rằng hàm này đúng.

## 6. Hai bộ dữ liệu bổ sung

- Bắt hàm trả vị trí ngược `(j, i)`: dùng `prices = [100, 400]`, `budget = 500`. Đáp án đúng là `(0, 1)`; hàm trả `(1, 0)` phải bị từ chối vì sai thứ tự.
- Bắt hàm ghép một giá với chính nó: dùng `prices = [250]`, `budget = 500`. Không có hai dịch vụ khác nhau để ghép nên đáp án phải là `None`; hàm trả `(0, 0)` phải bị từ chối.

## 7. Chi phí của bộ đối chiếu

Với `m` bộ dữ liệu, mỗi bộ có tối đa `n` giá, `brute` có hai vòng lặp nên tốn `O(n^2)` thời gian cho một bộ. `is_valid` gọi `brute` và kiểm tra kết quả trong thời gian `O(n^2)` tổng thể; do đó phần đối chiếu cho `m` bộ tốn `O(m * n^2)` thời gian, chưa tính thời gian chạy hàm ứng viên. Bộ nhớ phụ của `brute` và `is_valid` là `O(1)`; danh sách `wrong` trong `cross_check` có thể chứa tối đa `m` số thứ tự nên dùng `O(m)` bộ nhớ.

Bộ đối chiếu chỉ nên dùng dữ liệu nhỏ vì thuật toán vét cạn tăng theo bình phương số phần tử. Khi `n` lớn, số cặp cần thử tăng rất nhanh và việc kiểm tra sẽ chậm. Dữ liệu nhỏ vẫn có thể bao phủ các tình huống rỗng, một phần tử, trùng giá, nhiều đáp án, cặp không kề nhau và không có đáp án.

## 8. Kết quả `cross_check` sau khi sửa

Dùng sáu bộ dữ liệu trong kịch bản cuối tệp:

| Hàm | Các bộ sai |
|---|---|
| `find_hash` | Không có; `find_hash: đạt mọi bộ`. |
| `adjacent_only` | Bộ 6; `adjacent_only: sai ở bộ 6`. |
| Hàm luôn trả `None` | Các bộ 3, 4, 5, 6; `always_none: sai ở bộ 3, 4, 5, 6`. |

Hàm luôn trả `None` qua bộ 1 và 2 vì hai bộ đó thực sự không có cặp hợp lệ. Nó sai ở bốn bộ còn lại vì mỗi bộ đều có ít nhất một cặp đáp án nhưng hàm không trả về cặp nào.
