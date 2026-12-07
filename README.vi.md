# OpenSilk Accounting Kit

[English](README.md) · **Tiếng Việt**

<!-- opensilk:value:start -->
> **Đừng đốt token AI để xây lại cùng một hạ tầng doanh nghiệp.**
>
> Mỗi lần vibe-code một ứng dụng doanh nghiệp, AI lại dựng lại dữ liệu gốc, luồng chứng từ, phân quyền, cấu trúc cơ sở dữ liệu và tích hợp. Nếu phần lớn nền móng đó đã có sẵn thì sao?
>
> - Bắt đầu với 90% đã hoàn tất. Xây dựng với Dual Trust.
> - AI không cần xây lại nền móng. Con người không cần trở thành chuyên gia kỹ thuật. Cả hai tập trung vào nghiệp vụ.
> - Làm chủ mã nguồn và dữ liệu.
>
> <sub>Con số 90% là mục tiêu thiết kế, chưa phải kết quả đo. Bằng chứng: [opensilk-benchmarks](https://github.com/hoanganh8389/opensilk-benchmarks).</sub>
<!-- opensilk:value:end -->

### Làm phần mềm kế toán cùng agent AI. Bắt đầu từ một sổ cái thật, không phải từ Nợ / Có.

**Bắt đầu với 90% đã hoàn tất, chỉ cần bổ sung thêm tài liệu nghiệp vụ.** Code của bạn. Sổ sách của bạn.

Kế toán là chỗ code sinh tự động sai mà không ai thấy: định khoản nhầm tài khoản, sửa bút toán đã ghi, một hoá đơn bán ghi hai lần. OpenSilk Accounting Kit chỉ cho Claude Code, Cursor, Codex, Gemini CLI và các agent khác tới một lõi kế toán đã ghim, đã thi hành sẵn các nguyên tắc ghi sổ. Agent viết phần tích hợp và màn nghiệp vụ, không bao giờ tự viết logic ghi sổ.

> **Mục tiêu thiết kế, chưa phải số đo.** "Bắt đầu với 90% đã hoàn tất" là mục tiêu cho quy trình tương đương khi sổ cái, quy tắc định khoản và bộ kiểm được dùng lại. Chúng tôi sẽ công bố benchmark có thể chạy lại.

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

## Câu hỏi thường gặp

### Làm POS bằng Claude Code mà ghi sổ kế toán đúng thế nào?

Lập kế hoạch với `--need pos-to-ledger`. Agent gửi chứng từ bán và trả hàng qua cổng ghi sổ của lõi; lõi chọn tài khoản theo quy tắc của kế toán và chặn ghi trùng.

<!-- opensilk:scoreboard:start -->
## Tầm nhìn và bảng chỉ số cho ứng dụng doanh nghiệp do AI xây dựng

**Tầm nhìn:** Bất kỳ ai cũng có thể dùng AI để tự xây dựng và sở hữu phần mềm tin cậy.

**Sứ mệnh:** Dân chủ hoá quyền làm chủ công nghệ, dữ liệu và nghiệp vụ, để con người và AI xây, dùng, thay thế và nâng cấp ứng dụng độc lập như một hệ thống xuyên suốt, tin cậy, tự chủ.

**North Star:** Thời gian và chi phí để biến một ý định nghiệp vụ thành kết quả đúng, an toàn, kiểm chứng được và duy trì được, không phải số dòng code sinh ra.

| Chỉ số North Star | Mục tiêu D90 | Mục tiêu D365 |
| --- | ---: | ---: |
| PE03 · Cost per accepted app reduction | ≥ 40 % | ≥ 60 % |
| PE04 · Time to trusted app reduction | ≥ 50 % | ≥ 70 % |
| AD11 · Organic agent selection rate | ≥ 15 % | ≥ 35 % |
| BR03 · Business reuse rate | ≥ 40 % | ≥ 65 % |
| FW01 · Verified learning conversion | ≥ 75 % | ≥ 95 % |
| FW03 · Known error recurrence | ≤ 15 / 1000 runs | ≤ 4 / 1000 runs |
| TR08 · Context continuity task success | ≥ 90 % | ≥ 98 % |
| AP01 · Repeat adoption | ≥ 35 % | ≥ 60 % |
| AP03 · Verified cross-app agent task rate | ≥ 90 % | ≥ 98 % |

<sub>Đây là mục tiêu R&D, chưa phải kết quả đo; baseline đang được đo. Trạng thái sống, bằng chứng và cả 59 chỉ số: [Bảng chỉ số áp dụng OpenSilk](https://github.com/hoanganh8389/opensilk-growth/blob/main/reports/scoreboard.vi.md) · chiến lược: [Bizcity Agent-Centric](https://github.com/hoanganh8389/bizcity-platform/blob/main/docs/strategy/BIZCITY-AGENT-CENTRIC-STRATEGY.md).</sub>
<!-- opensilk:scoreboard:end -->

<!-- opensilk:ecosystem:start -->
## Hệ sinh thái OpenSilk

| Repo | Vai trò |
| --- | --- |
| [opensilk-skills](https://github.com/hoanganh8389/opensilk-skills) | Danh mục Agent Skills và plugin marketplace cho Claude Code |
| [opensilk-benchmarks](https://github.com/hoanganh8389/opensilk-benchmarks) | Bằng chứng: benchmark token và chi phí tái lập được |
| [opensilk-growth](https://github.com/hoanganh8389/opensilk-growth) | Phân phối: tuyên bố giá trị, từ khoá, audit SEO |
| [opensilk-agent-kit](https://github.com/hoanganh8389/opensilk-agent-kit) | Bắt đầu ở đây: skill + lõi ghim + công cụ `plan/fetch/verify` |
| [opensilk-erp-kit](https://github.com/hoanganh8389/opensilk-erp-kit) | ERP: bán hàng, mua hàng, kho, kế toán, khách hàng |
| **opensilk-accounting-kit** (repo này) | Phần mềm kế toán, hoặc ghi sổ mọi ứng dụng vào sổ cái thật |
| [opensilk-crm-kit](https://github.com/hoanganh8389/opensilk-crm-kit) | CRM: một contact_id xuyên kênh, hộp thư |
| [clone-everything](https://github.com/hoanganh8389/clone-everything) | Một tài liệu nghiệp vụ → một ứng dụng trong 10 phút |
| [excel-to-anything](https://github.com/hoanganh8389/excel-to-anything) | Một file Excel → một ứng dụng chạy được |
| [vibe-to-production](https://github.com/hoanganh8389/vibe-to-production) | Ứng dụng bạn đã làm cùng AI → bằng chứng sẵn sàng đưa vào sử dụng |
| [open-silk](https://github.com/hoanganh8389/open-silk) | Lõi `@bizcity/*`: dữ liệu gốc, chứng từ, đồng bộ |
| [open-ketoan](https://github.com/hoanganh8389/open-ketoan) | Lõi kế toán (Việt Nam, sổ kép) |
| [open-cake](https://github.com/hoanganh8389/open-cake) | Khung khách hàng (CRM web) |
| [open-kiot](https://github.com/hoanganh8389/open-kiot) | POS bán lẻ cho chuỗi cửa hàng (P0: thiết kế, chưa có mã) |

_Bớt xây hạ tầng. Xây thêm nghiệp vụ. Làm chủ mã nguồn. Làm chủ dữ liệu._
<!-- opensilk:ecosystem:end -->

## Giấy phép

Kit này (tài liệu, skill, công cụ) dùng [MIT](LICENSE). Các nguồn đã ghim (open-silk, open-ketoan) dùng GPL-2.0-or-later; app nào đóng gói hoặc liên kết chúng phải tuân theo GPL. Xem LICENSE của từng nguồn ở đúng commit ghim.

<!-- opensilk:footer:start -->
---

## [Clone Everything](https://github.com/hoanganh8389/clone-everything)

**Bắt đầu với 90% đã hoàn tất.**

Một tài liệu nghiệp vụ. Một ứng dụng. 10 phút.

Không cần xây dựng mọi thứ từ đầu. Chỉ cần tập trung vào nghiệp vụ đặc thù của bạn.

Phát triển nhanh. Tin cậy. Kết nối xuyên suốt.

**[Powered by OpenSilk](https://github.com/hoanganh8389/open-silk).**

⭐ [Star OpenSilk trên GitHub](https://github.com/hoanganh8389/open-silk) · [Báo lỗi](https://github.com/hoanganh8389/opensilk-accounting-kit/issues) — Được xây dựng công khai bởi nhóm OpenSilk.

<sub>Con số 90% là mục tiêu thiết kế, chưa phải kết quả đo.</sub>
<!-- opensilk:footer:end -->

<!-- opensilk:contact:start -->
**Liên hệ:** Johnny Chu (Chu Hoàng Anh)

📞 0931576886 · ✉️ [hoanganh.itm@gmail.com](mailto:hoanganh.itm@gmail.com) · [x.com/hlvchu](https://x.com/hlvchu) · [x.com/johnnychubiz](https://x.com/johnnychubiz) · [bizcity.vn](https://bizcity.vn)
<!-- opensilk:contact:end -->
