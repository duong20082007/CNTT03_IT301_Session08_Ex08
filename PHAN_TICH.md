# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?
- Sau play_first(), current trỏ tới bài đầu tiên là node ZM001.
- Sau next_song() kế tiếp, current dời sang node kế tiếp là ZM002.
- Trong mã hiện tại, prev_song() đang dùng nhầm liên kết self.current.next thay vì self.current.prev, nên từ ZM002 nó lại nhảy tới node ZM003.

## 2. Dòng lệnh cần sửa trong prev_song
- Cần sửa dòng:
  self.current = self.current.next
- Thành:
  self.current = self.current.prev

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?
- Ở lần bấm "Bài trước" thứ hai trong mã cũ, current đang ở bài cuối ZM003 
- Sau lệnh gán self.current = self.current.next, biến self.current nhận giá trị None.
- Ngay sau đó, câu lệnh return 'Đang phát: ' + self.current.value cố truy cập thuộc tính .value trên đối tượng None nên Python ném ngoại lệ AttributeError: 'NoneType' object has no attribute 'value'.

## 4. Vì sao phải kiểm tra biên trước khi dời current?
- Sau khi bị gán thành None do vượt quá biên, con trỏ current đã mất dấu hoàn toàn vị trí bài hát đang phát trước đó
- Vì vậy, bắt buộc phải kiểm tra điều kiện biên TRƯỚC khi thực hiện phép gán dời con trỏ, để nếu đang ở biên thì giữ nguyên self.current tại bài hát hiện tại.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current
- Đang ở bài cuối: self.current.next is None
- Đang ở bài đầu: self.current.prev is None

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?
- Với trình phát mới mở, thuộc tính self.current đang có giá trị là None.
- Trong mã hiện tại, khi gọi new_player.next_song(), chương trình báo lỗi AttributeError: 'NoneType' object has no attribute 'next' ngay tại dòng lệnh self.current = self.current.next.

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?
- Khi danh sách chưa có bài nào, mã hiện tại gán self.current = self.head rồi cố đọc self.current.value ở dòng return, gây lỗi AttributeError: 'NoneType' object has no attribute 'value'.
- Cách sửa: Kiểm tra if self.head is None: ở đầu phương thức play_first() và trả về ngay chuỗi 'Danh sách phát đang trống' mà không thay đổi self.current.

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?
- Với danh sách liên kết đôi: Mỗi lần bấm nút "Bài tiếp theo" hay "Bài trước" chỉ đi theo đúng một con trỏ trực tiếp, tốn đúng 1 bước O(1), bất kể danh sách có 3 bài hay 3.000 bài.
- Nếu dùng danh sách liên kết đơn: Mỗi node chỉ có con trỏ next hướng về sau, không có con trỏ prev. Để lùi về bài đứng ngay trước current, trình phát buộc phải xuất phát lại từ head và duyệt lần lượt từng node cho tới khi gặp node có node.next is current. Với danh sách N bài, thao tác này tốn tối đa N - 1 bước O(N)

## Bảng trạng thái (nên điền)

| Thao tác | current trước | current sau | Thông báo trả về |
|---|---|---|---|
| play_first() | None | ZM001 | Đang phát: ZM001 |
| next_song() | ZM001 | ZM002 | Đang phát: ZM002 |
| prev_song() | ZM002 | ZM001 | Đang phát: ZM001 |
| prev_song() | ZM001 | ZM001 | Đã ở bài đầu, không thể lùi. |
| next_song() ở ZM003 | ZM003 | ZM003 | Đã ở bài cuối, không thể chuyển tiếp. |