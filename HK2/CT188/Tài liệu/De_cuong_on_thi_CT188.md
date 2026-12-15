# Đề cương ôn thi CT188 - Nhập môn Lập trình web

## Cách đọc tài liệu này

Năm PDF trong thư mục này là nguồn bài giảng. Các mục có nhãn **Theo bài giảng** tóm tắt nội dung được trình bày trong slide. Các mục có nhãn **Kế hoạch ôn tập** là phần hệ thống hóa và bài luyện đề xuất, suy ra từ nội dung bài giảng và cách làm Lab1-Lab2; đây không phải đề thi chính thức.

Phạm vi người học đã nêu: thực hành làm tương tự Lab1-Lab2 nhưng thay nội dung; lý thuyết tập trung Chương 1-4 và kiến thức HTML/CSS/JavaScript.

## 1. Bức tranh tổng quát

### Theo bài giảng

- Internet là mạng các mạng dùng các giao thức truyền thông chuẩn hóa.
- WWW là không gian thông tin; tài nguyên được định danh toàn cầu bằng URI.
- Một trang Web thường kết hợp ba lớp:
  - HTML: cấu trúc và nội dung (**Structure**).
  - CSS: cách trình bày và bố cục (**Style**).
  - JavaScript: hành vi và tương tác (**Behaviour**).
- Client thường là trình duyệt; server lưu trữ và cung cấp tài nguyên hoặc chạy ứng dụng Web.
- Các bước phát triển website: tiếp nhận yêu cầu, phân tích, thiết kế, chọn giải pháp, lập trình, kiểm thử, xuất bản.

### Cần phân biệt

| Khái niệm | Ý nghĩa ngắn |
|---|---|
| Webpage | Một tài liệu/trang hiển thị trong trình duyệt |
| Website | Tập hợp các webpage liên kết, thường cùng tên miền |
| Homepage | Trang chủ, thường là điểm vào đầu tiên |
| Web server | Máy/phần mềm lưu và phục vụ tài nguyên Web |
| Web browser | Ứng dụng gửi yêu cầu và hiển thị Web |
| Hosting | Dịch vụ/môi trường lưu website để truy cập qua mạng |
| IP address | Địa chỉ số của thiết bị trên mạng |
| Domain/DNS | Tên dễ nhớ và hệ thống ánh xạ tên miền tới IP |
| URL | Địa chỉ định vị tài nguyên; gồm scheme, host, port, path, query, fragment |
| Bandwidth | Lượng dữ liệu có thể truyền trong một khoảng thời gian |

### HTTP và Client-Server

HTTP là giao thức tầng ứng dụng theo mô hình request-response. Trình duyệt gửi request, server xử lý và trả response gồm status, header và có thể có body. HTTP vốn stateless: mỗi request độc lập; ứng dụng muốn nhớ đăng nhập/giỏ hàng phải dùng cookie, session hoặc token.

Luồng Web điển hình: browser gửi request đến server → server chuyển cho Web application → application truy vấn/xử lý dữ liệu → tạo HTML → server trả về → browser tiếp tục tải CSS, JS, ảnh và dựng giao diện.

Static website chủ yếu là các file HTML/CSS/JS cố định. Dynamic website tạo nội dung tùy người dùng/thời điểm và thường có server-side code cùng cơ sở dữ liệu.

## 2. HTML - cấu trúc và biểu mẫu

### Khung HTML5 phải nhớ

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tên trang</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header>...</header>
  <main>...</main>
  <footer>...</footer>
  <script src="script.js" defer></script>
</body>
</html>
```

### Theo bài giảng

- HTML là ngôn ngữ đánh dấu siêu văn bản, không phải ngôn ngữ lập trình.
- Element thường gồm thẻ mở, nội dung và thẻ đóng; `img`, `input`, `meta`, `link` là phần tử void.
- Attribute nằm trong thẻ mở, dạng `name="value"`. Thuộc tính toàn cục thường gặp: `id`, `class`, `title`, `lang`, `hidden`, `data-*`.
- `id` nên duy nhất trong trang; `class` có thể dùng cho nhiều phần tử.
- Dùng entity cho ký tự đặc biệt: `&amp;`, `&lt;`, `&gt;`, `&quot;`, `&copy;`.
- Thẻ ngữ nghĩa: `header`, `nav`, `main`, `article`, `section`, `aside`, `footer` giúp cấu trúc rõ và hỗ trợ khả năng truy cập.
- Định dạng: `b/strong`, `i/em`, `u`, `mark`, `del`, `ins`, `sub`, `sup`; tiêu đề `h1` đến `h6`; đoạn văn `p`.
- `div` là block container; `span` là inline container.
- Ảnh dùng `img src alt`; liên kết dùng `a href`. Đường dẫn tương đối phải đúng vị trí thư mục.
- Danh sách: `ul` + `li` không thứ tự, `ol` + `li` có thứ tự, `dl` + `dt` + `dd` cho danh sách định nghĩa.
- Bảng: `table`, `caption`, `thead`, `tbody`, `tfoot`, `tr`, `th`, `td`; `colspan`/`rowspan` dùng để gộp ô.

### Form và GET/POST

```html
<form action="#" method="post">
  <label for="email">Email</label>
  <input id="email" name="email" type="email" required>
  <label for="message">Nội dung</label>
  <textarea id="message" name="message" rows="5"></textarea>
  <button type="submit">Gửi</button>
  <button type="reset">Hủy</button>
</form>
```

- `label[for]` phải khớp `input[id]`.
- Dữ liệu chỉ được gửi khi control có `name`.
- `required`, `min`, `max`, `step`, `minlength`, `maxlength`, `pattern`, `accept` là các ràng buộc HTML hữu ích.
- `radio`: cùng `name` để chỉ chọn một; mỗi lựa chọn có `value` khác nhau.
- `checkbox`: có thể chọn độc lập/nhiều; `checked` là mặc định.
- `select` chứa các `option`; `textarea` nhập nhiều dòng; `file` chọn tệp.
- GET đưa dữ liệu lên URL query, phù hợp tìm kiếm và dữ liệu không nhạy cảm. POST đặt dữ liệu trong request body, phù hợp form gửi dữ liệu.
- HTML validation chỉ là lớp kiểm tra phía client; dữ liệu thực tế vẫn cần kiểm tra phía server.

## 3. CSS - bộ chọn, ưu tiên và bố cục

### Cách nhúng CSS

```html
<link rel="stylesheet" href="styles.css">
```

Ngoài external CSS còn có internal CSS trong `<style>` và inline CSS qua thuộc tính `style`. External giúp dùng chung và tách nội dung khỏi trình bày.

### Cú pháp và selector

```css
selector {
  property: value;
}

* { box-sizing: border-box; }     /* universal */
p { color: #333; }                /* element */
#top { ... }                      /* id */
.card { ... }                     /* class */
input[type="email"] { ... }      /* attribute */
nav a { ... }                     /* descendant */
main > article { ... }            /* child */
h2 + p { ... }                    /* adjacent sibling */
h2 ~ p { ... }                    /* general sibling */
a:hover { ... }                   /* pseudo-class */
h1::after { ... }                 /* pseudo-element */
```

### Cascade và specificity

Khi rule xung đột, xét nguồn khai báo, specificity và thứ tự xuất hiện. Thứ tự specificity cơ bản: inline > `#id` > `.class`, `[attribute]`, pseudo-class > element/pseudo-element. `!important` có thể ghi đè nhưng nên hạn chế vì làm CSS khó bảo trì.

### Đơn vị, màu và chữ

- Đơn vị tuyệt đối: `px`.
- Đơn vị tương đối: `%`, `em`, `rem`, `vw`, `vh`, `vmin`, `vmax`.
- Màu: tên màu, hex (`#ff00aa`), `rgb()`, `rgba()`.
- Thuộc tính thường gặp: `font-family`, `font-size`, `font-weight`, `font-style`, `line-height`, `color`, `text-align`, `text-transform`, `text-decoration`, `letter-spacing`, `word-spacing`, `text-shadow`.
- Nền: `background-color`, `background-image`, `background-repeat`, `background-position`, `background-size`.

### Box model

Mỗi phần tử gồm content → padding → border → margin. `padding` là khoảng bên trong border; `margin` là khoảng bên ngoài. Dùng `box-sizing: border-box` để width/height bao gồm padding và border.

### Bố cục cần luyện theo Lab2

- `display: block`, `inline`, `inline-block`, `none`.
- Float và `flow-root` để bố trí ảnh cạnh đoạn văn; phải xử lý phần tử cha chứa float.
- Flexbox: `display: flex`, `flex-direction`, `flex-wrap`, `justify-content`, `align-items`, `gap`, `flex`, `order`.
- Grid: `display: grid`, `grid-template-columns`, `grid-template-areas`, `gap`.
- `position: static/relative/absolute/fixed/sticky`; phần tử absolute định vị theo ancestor gần nhất có position khác static.
- Media query là nền tảng của responsive design:

```css
@media (max-width: 700px) {
  nav a { float: none; display: block; }
  .products { display: block; }
}
```

## 4. JavaScript - ngôn ngữ và DOM

### Theo bài giảng

JavaScript là ngôn ngữ thông dịch chạy trong JavaScript engine của trình duyệt. HTML mô tả cấu trúc, CSS định dạng, JS tạo hành vi: phản hồi click/keyboard, thay đổi nội dung, hiệu ứng, kiểm tra form, cookie và giao tiếp server.

Mã JS có thể inline trong `<script>` hoặc external:

```html
<script src="script.js" defer></script>
```

`defer` giúp tải song song và chạy sau khi HTML được phân tích. JS phân biệt hoa thường; nên dùng `"use strict"` trong file script.

### Biến, kiểu và phạm vi

```js
let count = 0;
const TAX = 0.1;
var legacy = 'old';
```

Kiểu thường gặp: `undefined`, `null`, `boolean`, `number`, `string`, `object`; mảng và hàm là object theo nhiều ngữ cảnh. Phân biệt `==` (ép kiểu) và `===` (so sánh cả giá trị lẫn kiểu), ưu tiên `===`. Các hàm ép kiểu cần nhớ: `Number()`, `parseInt()`, `parseFloat()`. `NaN` không bằng chính nó; kiểm tra bằng `Number.isNaN()`.

### Điều khiển và hàm

Nắm cú pháp/ý nghĩa `if...else`, `switch`, `for`, `while`, `do...while`, `for...of`, `forEach`, `return`. Hàm nhận tham số, có thể trả về giá trị; callback là hàm truyền vào hàm khác.

```js
function total(price, quantity) {
  return price * quantity;
}

const prices = [10, 20, 30];
const doubled = prices.map(function (x) { return x * 2; });
```

### DOM

DOM biểu diễn HTML như cây node cha-con. Các thao tác phải nhớ:

```js
const title = document.getElementById('title');
const first = document.querySelector('.card');
const cards = document.querySelectorAll('.card');

title.textContent = 'Tiêu đề mới';
title.classList.add('active');
title.setAttribute('aria-live', 'polite');
```

Phân biệt `textContent` (văn bản), `innerText` (văn bản phụ thuộc hiển thị) và `innerHTML` (có thể đọc/ghi HTML). Tạo/chèn/xóa node bằng `createElement`, `append`, `appendChild`, `remove`, `removeChild`.

### Sự kiện

```js
const form = document.querySelector('#order-form');
form.addEventListener('submit', function (event) {
  event.preventDefault();
  // đọc dữ liệu, kiểm tra, cập nhật giao diện
});
```

Các nhóm sự kiện cần nhớ: `load`, `DOMContentLoaded`, `click`, `input`, `change`, `submit`, `focus`, `blur`, `keydown`, `keyup`, `mouseover`, `mouseout`, `resize`, `scroll`. Event object cung cấp `target`, `currentTarget`, `key`, `preventDefault()` và `stopPropagation()`.

### Form validation và RegExp

Kết hợp kiểm tra HTML (`required`, `type`, `min`, `max`, `pattern`) với JS khi cần thông báo tùy chỉnh. Khi submit, nếu sai: hiển thị lỗi, focus ô sai và `preventDefault()`.

```js
form.addEventListener('submit', function (event) {
  const password = document.querySelector('#password');
  if (password.value.length < 8) {
    event.preventDefault();
    password.focus();
    alert('Mật khẩu phải có ít nhất 8 ký tự');
  }
});
```

RegExp cần biết các ý chính: `/[0-9]/` chứa chữ số, `/[a-zA-Z]/` chứa chữ, `/.{8,}/` tối thiểu 8 ký tự; `test()` trả boolean, `exec()` trả kết quả khớp hoặc null.

### Object, Array, Date, Math và JSON

- Object: cặp key-value; truy cập `obj.key` hoặc `obj['key']`; có thể thêm/sửa/xóa thuộc tính.
- Array: `length`, `push`, `pop`, `shift`, `unshift`, `slice`, `splice`, `indexOf`, `includes`, `forEach`, `map`, `filter`.
- `Date` xử lý ngày giờ; `Math` cung cấp `round`, `floor`, `ceil`, `random`, `max`, `min`.
- JSON là định dạng dữ liệu, không phải ngôn ngữ lập trình. Key JSON phải dùng dấu ngoặc kép.

```js
const text = '{"name":"An","age":20}';
const student = JSON.parse(text);
const output = JSON.stringify(student);
```

## 5. Khung bài thực hành kiểu Lab1-Lab2

### Kế hoạch ôn tập (không phải đề chính thức)

Hãy luyện một website có nội dung mới, chẳng hạn cửa hàng sách, quán cà phê hoặc trung tâm thể thao. Nội dung thay đổi nhưng kỹ thuật giữ tương tự:

1. Tạo 3-5 trang có chung `header`, `nav`, `main`, `footer`; liên kết nội bộ bằng đường dẫn tương đối.
2. Lab HTML: thêm hình, video, liên kết, danh sách, bảng và ít nhất một form.
3. Lab CSS: tạo `styles.css` dùng chung; áp dụng selector, box model, Grid/Flexbox, hover, animation và media query.
4. Lab JavaScript: bắt sự kiện menu/nút/form; đọc dữ liệu từ DOM; cập nhật tổng tiền hoặc thông báo; kiểm tra dữ liệu trước submit.
5. Kiểm tra đường dẫn ảnh/CSS/JS, các `id` không trùng, label khớp input, button có đúng `type`, form có đúng `method`.
6. Mở từng trang ở trình duyệt, dùng DevTools Console kiểm tra lỗi JS và Network/Elements kiểm tra file không bị 404.

### Mẫu chức năng JS nên luyện

```html
<form id="order-form">
  <input id="quantity" type="number" min="1" value="1">
  <input id="price" type="number" min="0" value="25000">
  <button type="submit">Tính tiền</button>
</form>
<p id="result"></p>
<script src="script.js" defer></script>
```

```js
document.querySelector('#order-form').addEventListener('submit', function (event) {
  event.preventDefault();
  const quantity = Number(document.querySelector('#quantity').value);
  const price = Number(document.querySelector('#price').value);
  const result = document.querySelector('#result');

  if (!Number.isInteger(quantity) || quantity < 1 || price < 0) {
    result.textContent = 'Dữ liệu không hợp lệ';
    return;
  }
  result.textContent = `Thành tiền: ${(quantity * price).toLocaleString('vi-VN')} đ`;
});
```

## 6. Checklist trước khi nộp bài thực hành

- [ ] Mở được tất cả trang từ menu; logo quay về trang chủ.
- [ ] Mỗi HTML có `<!DOCTYPE html>`, `lang`, `charset`, `title`.
- [ ] CSS và JS dùng đường dẫn tương đối, không dùng đường dẫn riêng trên máy.
- [ ] Ảnh có `alt`; label khớp `for/id`; mỗi `id` chỉ xuất hiện một lần.
- [ ] Form có `name`, `method`, `action` phù hợp; nút submit/reset đúng chức năng.
- [ ] Radio cùng `name`; checkbox/radio mặc định đúng; select có đủ option.
- [ ] Flex/Grid không làm tràn khung; ảnh có `max-width: 100%`; thử cửa sổ hẹp.
- [ ] Không có lỗi đỏ trong Console; không có tài nguyên 404.
- [ ] Không dùng JavaScript inline nếu đề yêu cầu file ngoài; không đưa file rác vào ZIP.

## 7. Các câu hỏi lý thuyết tự kiểm tra

1. Phân biệt Internet, WWW, webpage, website, web server, browser và hosting.
2. Phân tích URL và mô tả một chu trình HTTP request-response.
3. Vì sao HTTP gọi là stateless? Cookie/session/token giải quyết vấn đề gì?
4. Static website khác dynamic website ở dữ liệu, ngôn ngữ và mức tương tác thế nào?
5. Viết khung HTML5 có liên kết CSS ngoài và JS ngoài.
6. Phân biệt `id`, `class`, block element và inline element.
7. So sánh GET và POST; giải thích `required`, `name`, `label for`.
8. Viết selector cho phần tử con trực tiếp, hậu duệ, hover và pseudo-element.
9. Tính specificity của các selector và giải thích rule nào thắng.
10. Phân biệt margin, padding, border; giải thích `box-sizing`.
11. Khi nào dùng Flexbox, khi nào dùng Grid?
12. So sánh `var`, `let`, `const`, function scope và block scope.
13. Phân biệt `==`, `===`, `undefined`, `null`, `NaN`.
14. Chọn phần tử bằng `getElementById`, `querySelector`, `querySelectorAll`.
15. Phân biệt `textContent`, `innerText`, `innerHTML`.
16. Viết xử lý `click` và `submit` có `preventDefault()`.
17. Viết kiểm tra form không rỗng và mật khẩu tối thiểu 8 ký tự.
18. Phân biệt `JSON.parse()` và `JSON.stringify()`.

## Nguồn trong thư mục

- `Chuong 0_Gioi thieu hoc phan_Slide GV.pdf`
- `Chuong 1_Tong quan ve Web_Slide GV.pdf`
- `Chuong 2_Ngôn ngữ HTML_Slide GV_rev2.pdf`
- `Chuong 3_Cascading Style Sheets.pdf`
- `Chuong 4 JavaScript.pdf`
- `../Bài tập/BaiTap_Lab1/CT188_Lab1.pdf`
- `../Bài tập/BaiTap_Lab2/CT188_Lab2.pdf`

