# OpenSilk Accounting Kit

[English](README.md) · **Tiếng Việt**

### Làm phần mềm kế toán cùng agent AI. Bắt đầu từ một sổ cái thật, không phải từ Nợ / Có.

**Hướng tới giảm tới 90% token AI so với để AI tự thiết kế kế toán từ đầu. Code của bạn. Sổ sách của bạn.**

Kế toán là chỗ code sinh tự động sai mà không ai thấy: định khoản nhầm tài khoản, sửa bút toán đã ghi, một hoá đơn bán ghi hai lần. OpenSilk Accounting Kit chỉ cho Claude Code, Cursor, Codex, Gemini CLI và các agent khác tới một lõi kế toán đã ghim, đã thi hành sẵn các nguyên tắc ghi sổ. Agent viết phần tích hợp và màn nghiệp vụ, không bao giờ tự viết logic ghi sổ.

> **Mục tiêu thiết kế, chưa phải số đo.** "Tới 90%" là mục tiêu cho quy trình tương đương khi sổ cái, quy tắc định khoản và bộ kiểm được dùng lại. Chúng tôi sẽ công bố benchmark có thể chạy lại.

## Bốn nguyên tắc lõi thi hành

1. **Không có chứng từ hợp lệ thì không có bút toán.** Mọi bút toán truy được về chứng từ nguồn và phiên bản.
2. **Sổ cái chỉ thêm.** Sai thì điều chỉnh hoặc đảo bằng chứng từ; lịch sử giữ nguyên.
3. **Một cửa ghi sổ.** Giao diện, POS, API, module hay AI đều đi qua lõi kế toán.
4. **Kế toán sở hữu cấu hình định khoản.** App gửi loại chứng từ và mã danh mục, không tự chọn tài khoản.

## Agent dùng lại những gì

| Năng lực | Nguồn (đã ghim) | Trạng thái |
| --- | --- | --- |
| Cửa ghi sổ: nộp chứng từ, tiền kiểm, định khoản thử | [open-ketoan](https://github.com/hoanganh8389/open-ketoan) | có |
| Quy tắc định khoản do kế toán cấu hình | open-ketoan | có |
| Hướng dẫn tích hợp: POS, bán online, CRM, mua hàng, kho, tài sản | open-ketoan | có |
| Mọi lần từ chối đều có mã, cách sửa và căn cứ pháp lý | open-ketoan | có |
| Kiểm vòng đời: mua → kho → bán → giá vốn → lãi lỗ → khoá kỳ | open-ketoan | một phần (giá vốn bình quân tháng; FIFO trong lộ trình) |
| Danh mục hàng hoá, bộ cấu hình theo ngành, MCP cho trợ lý AI, tài sản cố định, module | open-ketoan | một phần |
| Tính giá thành sản xuất | open-ketoan | kế hoạch (cổng chưa mở) |
| Module, chứng từ, định danh | [open-silk](https://github.com/hoanganh8389/open-silk) `v0.7.0` | một phần |

Trạng thái, giới hạn và tệp cần đọc: [`opensilk.json`](opensilk.json).

> **Phạm vi pháp lý.** Lõi có sẵn bộ luật kế toán **Việt Nam**. Bộ luật này viết cho doanh nghiệp Việt Nam; với nước khác, hệ thống tài khoản, thuế và hoá đơn điện tử chưa có, agent sẽ nói rõ thay vì tự chế.

## Hai cách dùng

- **Làm phần mềm kế toán của bạn**: dự án là một bản clone open-ketoan ở commit đã ghim, mở rộng bằng module.
- **Nối một app vào sổ**: POS, shop, CRM hay app kho gửi chứng từ tới máy chủ open-ketoan đang chạy và đọc công nợ, tồn kho từ đó.

## Bắt đầu nhanh

Cần Node ≥ 22.12 và git.

```bash
git clone https://github.com/hoanganh8389/opensilk-accounting-kit.git
cd opensilk-accounting-kit
node tools/opensilk.mjs install-skill --project ../shop-cua-toi
node tools/opensilk.mjs plan --project ../shop-cua-toi --need shop-to-ledger,purchasing-inventory
```

Mở `shop-cua-toi` bằng agent và nói:

```text
Dùng skill opensilk-accounting để ghi sổ đơn bán online, hàng trả lại và phiếu nhập
mua của nhà cung cấp. Lập kế hoạch trước, hỏi trước khi cài hay sửa gì, và chỉ báo
xong khi bộ kiểm của lõi kế toán ra PASS.
```

| Lệnh | Làm gì |
| --- | --- |
| `plan --need a,b` | chỉ đọc: dùng lại / chưa có / tự viết / vướng |
| `fetch [--dry-run]` | chép từng nguồn đã ghim vào `.opensilk/<id>`, chỉ đọc |
| `deps --need a,b` | URL gói `@bizcity/*` đã ghim cho `package.json` |
| `verify` | đúng commit, không sửa nguồn, đủ tệp, gói đúng bản, Node |
| `install-skill` | chép skill vào `.claude/skills/` và `.agents/skills/` |

Nhu cầu: `accounting-system`, `pos-to-ledger`, `shop-to-ledger`, `crm-to-ledger`, `purchasing-inventory`, `fixed-assets`, `accounting-module`, `ai-assistant`, `manufacturing`.

## Ghi chú

- Kit anh em: [opensilk-agent-kit](https://github.com/hoanganh8389/opensilk-agent-kit), [opensilk-crm-kit](https://github.com/hoanganh8389/opensilk-crm-kit), [opensilk-erp-kit](https://github.com/hoanganh8389/opensilk-erp-kit).
- Kit không thay lời khuyên kế toán, thuế hay pháp lý. Nhờ kế toán rà quy tắc định khoản và báo cáo trước khi dùng thật.

## Giấy phép

Kit này (tài liệu, skill, công cụ) dùng [MIT](LICENSE). Các nguồn đã ghim (open-silk, open-ketoan) dùng GPL-2.0-or-later; app nào đóng gói hoặc liên kết chúng phải tuân theo GPL. Xem LICENSE của từng nguồn ở đúng commit ghim.
