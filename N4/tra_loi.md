# Trả lời S11-N4

## 1. Bề rộng thẻ

- 390 px: 358 px
- 768 px: 360 px
- 1024 px: 236 px
- 1280 px: 300 px

## 2. Thử `flex-basis: 50%` ở khối 768 px

Mỗi dòng chỉ có 1 thẻ. Hai thẻ có tổng kích thước cơ sở bằng 100% chiều rộng vùng chứa, nhưng còn phải dành thêm 1rem cho `gap`. Vì vậy, hai thẻ không thể cùng nằm trên một dòng và thẻ thứ hai bị chuyển xuống dòng tiếp theo.
