# Tự làm bản tin buổi sáng bằng vài dòng lệnh PowerShell (không cần cài app)

Dành cho máy không được cài phần mềm, nhưng đã được dùng Copilot, Gemini, ChatGPT hoặc Claude.

> **Máy công ty thì hỏi IT trước.** Chỉ dùng công cụ AI và loại dữ liệu công ty cho phép. Tên tệp cũng là dữ liệu.
> Nếu công ty chặn PowerShell thì dừng lại, đừng tìm cách lách; dùng [cách không cần lệnh](#không-dùng-powershell-cũng-được).

Không cần quyền admin, không cần đổi cài đặt: bạn dán lệnh trực tiếp, không chạy file script nào.

## Bước 1. Tạo bản tin
Mở **Windows PowerShell** (mở bình thường). Sửa đường dẫn thư mục và trang AI ở hai dòng đầu, rồi dán cả khối và bấm Enter.

```powershell
$ThuMuc = "D:\MoM"                               # thư mục chứa biên bản họp của bạn
$TrangAI = "https://m365.cloud.microsoft/chat"   # trang AI công ty cho phép

$cauLenh = @'
Bạn là trợ lý công việc của tôi. Lập "bản tin buổi sáng" ngắn, đọc trong 2 phút, bằng tiếng Việt:
1. Tối đa 5 việc cần làm hôm nay, việc gấp xếp trước: hạn, vai trò của tôi, ai đang chờ tôi.
2. Việc tôi đang chờ người khác trả lời.
3. Tệp nào nên mở trước, vì sao.
4. Nếu chỉ làm được một việc hôm nay thì làm việc nào.
Chỉ dùng thông tin tôi đưa. Không đoán nội dung tệp chỉ từ tên. Thiếu thông tin thì hỏi lại tôi.
'@
$tep = Get-ChildItem -LiteralPath $ThuMuc -Recurse -File |
  Where-Object { $_.LastWriteTime -gt (Get-Date).AddDays(-3) -and $_.Name -notlike '~$*' } |
  Sort-Object LastWriteTime -Descending | Select-Object -First 30
$ds = ($tep | ForEach-Object { "- $($_.Name)" }) -join "`n"
$banTin = "$cauLenh`nHôm nay: $(Get-Date -Format 'dd/MM/yyyy')`nTệp sửa trong 3 ngày:`n$ds"
$banTin                      # xem trước những gì sẽ chép
Set-Clipboard $banTin
Start-Process $TrangAI
```

Sang trang AI, bấm **Ctrl+V**, đọc lại, đính kèm tệp cần thiết rồi mới gửi.
Lần sau: lưu khối lệnh vào Notepad để dán lại.

## Bước 2 (tuỳ chọn). Tự mở trang AI lúc 07:30 mỗi ngày

```powershell
$a = New-ScheduledTaskAction -Execute "explorer.exe" -Argument "https://m365.cloud.microsoft/chat"
$t = New-ScheduledTaskTrigger -Daily -At 07:30
Register-ScheduledTask -TaskName "BanTinBuoiSang" -Action $a -Trigger $t
```

Bỏ lịch: `Unregister-ScheduledTask -TaskName "BanTinBuoiSang" -Confirm:$false`

Lịch chỉ mở trang. Việc dán và gửi vẫn do bạn làm.

## Không dùng PowerShell cũng được
Chép đoạn câu lệnh nằm giữa `@'` và `'@` ở trên, dán vào AI, đính kèm biên bản họp. Đặt một lịch nhắc mỗi sáng và để câu lệnh trong ghi chú của lịch.

## Các lệnh này làm gì
| Làm | Không làm |
|---|---|
| Liệt kê **tên** tệp sửa trong 3 ngày (tối đa 30) | Không đọc nội dung tệp |
| Chép câu lệnh vào clipboard, mở trang AI | Không tự dán, không tự gửi |
| Đặt lịch cho riêng tài khoản của bạn | Không đụng Outlook hay email |

Có ý sửa câu lệnh cho nghề của bạn? Gửi ở [Issues](https://github.com/hoangdaohuy/MorningCareerBrief/issues) hoặc mở Pull Request.
