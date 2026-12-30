---
title: "Cho AI đăng nhập phần mềm kế toán: lỗi ở nhân viên hay ở quản trị?"
description: "Một kế toán để AI tự hạch toán bằng tài khoản của mình. MISA đã có Open API: doanh nghiệp nên cho AI làm đến đâu, bằng cửa nào, và ai chịu trách nhiệm?"
publishDate: 2026-12-30T04:00:00Z
image: '~/assets/images/insights/cho-ai-dang-nhap-phan-mem-ke-toan/tr-20-og-cover-vi.png'
coverImage: '~/assets/images/insights/cho-ai-dang-nhap-phan-mem-ke-toan/tr-20-og-cover-vi.png'
ogImage: '~/assets/images/insights/cho-ai-dang-nhap-phan-mem-ke-toan/tr-20-og-cover-vi.png'
coverImageAlt: "Hai khối cạnh nhau: dặn AI đừng xóa, và không cấp quyền xóa cho AI."
translationId: ai-agent-accounting-access
lang: vi
category: trending
contentType: Analysis
funnelStage: [Understanding]
audience: [CEO, CFO, Kế toán trưởng]
primaryKeyword: "dùng AI trong kế toán an toàn"
secondaryKeywords: [MISA API, MISA MCP, AI tự hạch toán, phân quyền AI agent, kiểm soát nội bộ kế toán, AI agent kế toán]
ctaPrimaryText: "Làm AI Readiness Assessment"
ctaSubtitle: "Xác định mức độ sẵn sàng AI của doanh nghiệp bạn"
assessmentHref: /readiness/ai
draft: false
---

> **Tóm tắt cho CEO**
>
> - Rủi ro lớn không nằm ở việc AI biết hạch toán, mà ở việc AI được dùng tài khoản nào và được làm gì.
> - MISA đã công bố Open API cho AMIS Kế toán. Theo tài liệu, phần mềm ngoài gửi **đề nghị sinh chứng từ**, còn kế toán lập chứng từ trong AMIS.
> - API không phải là "chỉ đọc": cùng kết nối đó còn sửa, xóa đề nghị và tạo danh mục.
> - Các bộ MCP cho MISA mà chúng tôi tìm thấy là dự án độc lập. Cần thẩm định như mọi phần mềm được chạm vào sổ sách.
> - Trước khi kỷ luật, hãy hỏi công ty đã quy định gì về AI, và quy định đó có nằm trong nội quy không.
> - Trước khi cho dùng, hãy quyết định mức quyền, người duyệt và cách lưu vết.

Một người làm nghề kế toán [kể trên TikTok](https://vt.tiktok.com/YSJdSVdX81/) rằng họ đã cho một kế toán tổng hợp nghỉ việc. Theo lời kể, bạn ấy để một AI agent điều khiển trình duyệt, đăng nhập tài khoản MISA của mình và tự hạch toán. Tài khoản đó có quyền sửa, xóa và ghi sổ. Công ty đang rà lại các bút toán và nhật ký truy cập.

Đây là lời kể từ một phía, chúng tôi không kiểm chứng được. Video cũng không cho biết công ty đã có quy định dùng AI hay chưa. Bài này vì thế không phán xét việc cho nghỉ đúng hay sai. Câu hỏi đáng bàn là: **nếu chuyện đó xảy ra ở doanh nghiệp bạn ngày mai, điều gì ngăn nó lại?**

## Vấn đề không phải là AI hạch toán đúng hay sai

Đọc hóa đơn, đọc sổ phụ ngân hàng và đề xuất định khoản là phần việc tốn thời gian, và là chỗ AI giúp được nhiều. Chính người kể cũng nói họ không phản đối dùng AI.

Điều đáng lo nằm ở bốn điểm.

**Quyền của người trở thành quyền của máy.** Khi AI đăng nhập bằng tài khoản kế toán, nó làm được mọi thứ người đó làm được. Một câu dặn "đừng sửa, đừng xóa" chỉ là yêu cầu. Không cấp quyền mới là kiểm soát.

**Khó biết ai đã làm.** Nhật ký hệ thống ghi theo tài khoản. Nếu người và AI dùng chung một tài khoản, việc tách thao tác của hai bên sẽ rất khó.

**Sai một lần cũng phải trả giá.** Một bút toán sai kỳ, sai tài khoản hay một chứng từ bị xóa có thể đi vào báo cáo trước khi có người nhận ra.

**Trách nhiệm không chuyển sang AI.** Điều 28 Thông tư 99/2025/TT-BTC đặt yêu cầu về phần mềm kế toán, trong đó việc sửa nội dung đã ghi sổ [phải để lại dấu vết theo trình tự thời gian](https://luatvietnam.vn/tin-van-ban-moi/quy-dinh-ve-su-dung-phan-mem-ke-toan-tu-01-01-2026-186-105041-article.html). Người quản lý, kế toán trưởng hoặc phụ trách kế toán và người liên quan chịu trách nhiệm về số liệu do phần mềm tạo ra. Năm 2026 cũng là năm tài chính đầu tiên nhiều doanh nghiệp khóa sổ theo Thông tư này.

OWASP gọi nhóm rủi ro này là [Excessive Agency](https://genai.owasp.org/llmrisk/llm06/): hệ thống AI được trao nhiều chức năng, quyền hoặc tự chủ hơn mức công việc cần. Khuyến nghị chính là cấp quyền tối thiểu, yêu cầu người duyệt với thao tác tác động lớn, và để hệ thống đích tự kiểm soát quyền thay vì trông vào AI tự quyết.

<figure class="not-prose my-10" role="group" aria-label="Kế toán và AI agent dùng chung một tài khoản, nên quyền và dấu vết bị trộn lẫn">
<div class="mx-auto max-w-xl text-center"><div class="grid grid-cols-2 gap-4"><div class="rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900 "><p class="font-bold leading-snug text-heading">Kế toán</p></div><div class="rounded-2xl border-2 p-4 border-violet-600/50 bg-violet-50 dark:border-violet-400/50 dark:bg-violet-950/40 "><p class="font-bold leading-snug text-heading">AI agent</p></div></div><svg aria-hidden="true" viewBox="0 0 100 32" preserveAspectRatio="none" class="h-8 w-full text-violet-600 dark:text-violet-300" fill="none" stroke="currentColor" stroke-width="2"><path vector-effect="non-scaling-stroke" d="M25 0V16H75V0M50 16V32"/></svg><div class="rounded-2xl border-2 p-4 border-violet-600/50 bg-violet-50 dark:border-violet-400/50 dark:bg-violet-950/40 "><p class="font-bold leading-snug text-heading">Một tài khoản phần mềm kế toán</p><p class="mt-1 text-sm text-muted">Sửa · xóa · ghi sổ</p></div><div aria-hidden="true" class="py-1 text-center text-xl leading-none text-primary dark:text-blue-300">↓</div><div class="grid gap-3 sm:grid-cols-2"><div class="rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900 "><p class="font-bold leading-snug text-heading">Sổ kế toán</p><p class="mt-1 text-sm text-muted">Nhận mọi thao tác như của người dùng</p></div><div class="rounded-2xl border-2 p-4 border-violet-600/50 bg-violet-50 dark:border-violet-400/50 dark:bg-violet-950/40 "><p class="font-bold leading-snug text-heading">Nhật ký</p><p class="mt-1 text-sm text-muted">Khó tách thao tác của người và của AI</p></div></div></div>
<figcaption class="mt-2 text-center text-sm italic text-muted">Hình 1. Dùng chung tài khoản: AI mang theo mọi quyền của người.</figcaption>
</figure>

## MISA đang mở cửa nào cho phần mềm và AI?

Cho AI bấm chuột trên trình duyệt không phải con đường duy nhất.

### Open API của AMIS Kế toán

MISA công bố [Open API cho AMIS Kế toán](https://developer.misa.vn/products-openapi/AMISKT) và [tài liệu kết nối](https://actdocs.misa.vn/g2/graph/ACTOpenAPIHelp/index.html). Quản trị viên bật tính năng cho phép phần mềm khác đẩy dữ liệu, rồi lấy mã kết nối của công ty.

Theo tài liệu, có ba nhóm thao tác đáng chú ý:

- **Ghi:** gửi hoặc cập nhật đề nghị sinh chứng từ; xóa đề nghị; tạo danh mục.
- **Đọc:** danh mục, công nợ, tồn kho, thông tin công ty, tình trạng thanh toán của chứng từ bán hàng.
- **Xử lý bất đồng bộ:** phản hồi "thành công" nghĩa là yêu cầu đã vào hàng đợi, chưa phải dữ liệu đã đúng.

Điểm quan trọng nhất: thứ được đẩy sang là **đề nghị**. Kế toán vào AMIS để lập chứng từ từ đề nghị đó. Trong phần tài liệu chúng tôi đọc được, không có hàm ghi sổ.

Đây là một chốt kiểm soát tốt, nhưng chưa đủ. Đề nghị có thể bị sửa hoặc xóa qua API. Chúng tôi cũng không thấy tài liệu mô tả bước duyệt cho danh mục, hay một mã kết nối chỉ đọc. Hãy hỏi MISA hoặc đơn vị tích hợp ba điểm này trước khi dùng.

<figure class="not-prose my-10" role="group" aria-label="Luồng Open API: phần mềm ngoài gửi đề nghị sinh chứng từ, kế toán lập chứng từ; kết nối còn các thao tác khác">
<div class="grid gap-2 text-center md:grid-cols-[1fr_auto_1fr_auto_1fr]"><div class="rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900 "><p class="font-bold leading-snug text-heading">Phần mềm ngoài hoặc công cụ AI</p><p class="mt-1 text-sm text-muted">Gửi qua Open API</p></div><div aria-hidden="true" class="self-center text-center text-xl leading-none text-primary dark:text-blue-300"><span class="md:hidden">↓</span><span class="hidden md:inline">→</span></div><div class="rounded-2xl border-2 p-4 border-primary/40 bg-blue-50 dark:border-blue-400/40 dark:bg-slate-800 "><p class="font-bold leading-snug text-heading">Đề nghị sinh chứng từ</p><p class="mt-1 text-sm text-muted">Chưa phải chứng từ đã ghi sổ</p></div><div aria-hidden="true" class="self-center text-center text-xl leading-none text-primary dark:text-blue-300"><span class="md:hidden">↓</span><span class="hidden md:inline">→</span></div><div class="rounded-2xl border-2 p-4 border-primary/40 bg-blue-50 dark:border-blue-400/40 dark:bg-slate-800 "><p class="font-bold leading-snug text-heading">Kế toán lập chứng từ trong AMIS</p><p class="mt-1 text-sm text-muted">Chốt kiểm soát của con người</p></div></div><div class="mt-4 rounded-2xl border-2 border-dashed p-4 border-violet-600/50 bg-violet-50 dark:border-violet-400/50 dark:bg-violet-950/40"><p class="font-bold text-heading">Cùng kết nối đó còn cho phép</p><ul class="mt-2 grid gap-2 text-sm text-muted sm:grid-cols-3"><li>Sửa, xóa đề nghị</li><li>Tạo danh mục</li><li>Đọc công nợ, tồn kho</li></ul></div>
<figcaption class="mt-2 text-center text-sm italic text-muted">Hình 2. Đề nghị là chốt kiểm soát tốt, nhưng API không phải chỉ đọc.</figcaption>
</figure>

### MCP: cửa để AI agent gọi công cụ

MCP (Model Context Protocol) là chuẩn để trợ lý AI gọi các công cụ bên ngoài. Tính đến ngày 30/12/2026, chúng tôi **chưa tìm thấy MCP do chính MISA công bố** cho AMIS Kế toán. Có các dự án do bên thứ ba phát triển, ví dụ:

- [misa-mcp](https://github.com/andyluu98/misa-mcp): bọc Open API của nhiều sản phẩm MISA. Dự án tự ghi rõ không phải sản phẩm chính thức. Mặc định chỉ đọc; muốn ghi phải bật một biến cấu hình. Để dùng cần tài khoản nhà phát triển và ứng dụng được MISA phê duyệt.
- [hp-mcp-misa](https://github.com/HuuPhucGL/hp-mcp-misa): dành cho MISA SME cài trên máy, không dành cho AMIS. Công cụ đọc cơ sở dữ liệu và ghi gián tiếp qua mẫu Excel nhập khẩu.

Chúng tôi chưa cài đặt hay kiểm thử các dự án này và không khuyến nghị dự án nào. Có hai chi tiết nên đọc kỹ. Với misa-mcp, một công tắc ghi áp dụng chung cho tạo, sửa, xóa, phát hành và ký. Ngoài ra, nếu ứng dụng AI không hỗ trợ hộp xác nhận cho người dùng, mã xác nhận được trả về cho bên gọi. Khi đó, đừng coi nó là bằng chứng rằng **một con người** đã duyệt.

## Bốn mức quyền: chọn trước, rồi mới chọn công cụ

<figure class="not-prose my-10" role="group" aria-label="Bốn mức quyền của AI trong kế toán, từ chuẩn bị file đến toàn quyền (không cấp)">
<ol class="space-y-3"><li class="grid gap-3 rounded-2xl border-2 p-4 md:grid-cols-[9rem_1fr_1fr] border-primary/40 bg-blue-50 dark:border-blue-400/40 dark:bg-slate-800"><p class="font-bold text-heading">1. Chuẩn bị</p><div><p class="font-semibold text-heading">Đọc hóa đơn, sổ phụ; lập file import</p><p class="mt-1 text-sm text-muted">Kết nối: không vào phần mềm kế toán</p></div><div><p class="text-xs font-bold uppercase tracking-wide text-muted">Chốt kiểm soát</p><p class="mt-1 text-sm text-heading">Kế toán đối chiếu và tự nhập</p></div></li><li class="grid gap-3 rounded-2xl border-2 p-4 md:grid-cols-[9rem_1fr_1fr] border-primary/40 bg-blue-50 dark:border-blue-400/40 dark:bg-slate-800"><p class="font-bold text-heading">2. Đọc</p><div><p class="font-semibold text-heading">Tra cứu, đối chiếu, chỉ ra bất thường</p><p class="mt-1 text-sm text-muted">Kết nối: công cụ chỉ đọc hoặc tài khoản chỉ xem</p></div><div><p class="text-xs font-bold uppercase tracking-wide text-muted">Chốt kiểm soát</p><p class="mt-1 text-sm text-heading">Không có thao tác ghi</p></div></li><li class="grid gap-3 rounded-2xl border-2 p-4 md:grid-cols-[9rem_1fr_1fr] border-primary/40 bg-blue-50 dark:border-blue-400/40 dark:bg-slate-800"><p class="font-bold text-heading">3. Đề nghị</p><div><p class="font-semibold text-heading">Gửi đề nghị sinh chứng từ</p><p class="mt-1 text-sm text-muted">Kết nối: Open API, chỉ mở đúng hàm cần thiết</p></div><div><p class="text-xs font-bold uppercase tracking-wide text-muted">Chốt kiểm soát</p><p class="mt-1 text-sm text-heading">Kế toán lập và ghi sổ trong AMIS</p></div></li><li class="grid gap-3 rounded-2xl border-2 p-4 md:grid-cols-[9rem_1fr_1fr] border-violet-600/50 bg-violet-50 dark:border-violet-400/50 dark:bg-violet-950/40 border-dashed"><p class="font-bold text-heading">4. Toàn quyền</p><div><p class="font-semibold text-heading">Ghi sổ, sửa, xóa chứng từ</p><p class="mt-1 text-sm text-muted">Kết nối: tài khoản của người</p></div><div><p class="text-xs font-bold uppercase tracking-wide text-muted">Chốt kiểm soát</p><p class="mt-1 text-sm text-heading">Không cấp</p></div></li></ol>
<p class="mt-3 text-center text-xs text-muted">Công cụ thảo luận định hướng của OKELAS, không phải phương pháp luận được chứng nhận.</p><figcaption class="mt-2 text-center text-sm italic text-muted">Hình 3. Chọn mức quyền trước, rồi mới chọn công cụ.</figcaption>
</figure>

**Mức 1** là cách người kể trong video đang hướng dẫn: AI dựng file Excel, kế toán xem lại và tự nhập. Nó dễ bắt đầu nhất. Điểm yếu là việc xem lại dễ thành thủ tục. Hãy quy định người duyệt phải đối chiếu gì: số dòng, tổng tiền, mã số thuế, tài khoản, kỳ kế toán, hóa đơn trùng.

**Mức 3** đáng cân nhắc khi lượng chứng từ lớn. Công cụ trung gian chỉ nên mở hàm đọc và hàm gửi đề nghị. Hàm xóa và các hàm ghi khác không nên xuất hiện trong danh sách công cụ của AI. Người kể trong video cũng nhấn mạnh nguyên tắc này: cho đọc, cho đẩy chứng từ, không cho ghi sổ, sửa hay xóa.

**Nếu vẫn dùng trình duyệt**, hãy tạo một người dùng riêng cho AI. AMIS cho [phân quyền theo vai trò, theo từng chức năng](https://helpact.misa.vn/kb/phan-quyen-cho-vai-tro/) như sử dụng, thêm, sửa, xóa, in. Vai trò quản trị có toàn quyền, nên tuyệt đối không dùng cho AI. Sau đó đăng nhập thử và kiểm tra những gì tài khoản đó thực sự làm được.

## Sáu câu cần trả lời trước khi cho phép

<figure class="not-prose my-10" role="group" aria-label="Sáu câu cần trả lời trước khi cho AI truy cập: danh tính, quyền, người duyệt, dấu vết, dữ liệu, sự cố">
<ol class="grid gap-3 sm:grid-cols-2"><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">1</span><div><p class="font-bold leading-snug text-heading">Danh tính</p><p class="mt-1 text-sm text-muted">AI dùng danh tính nào? Có tách khỏi tài khoản của nhân viên không?</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">2</span><div><p class="font-bold leading-snug text-heading">Quyền</p><p class="mt-1 text-sm text-muted">Danh tính đó làm được gì? Đã thử thao tác bị cấm chưa?</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">3</span><div><p class="font-bold leading-snug text-heading">Người duyệt</p><p class="mt-1 text-sm text-muted">Ai duyệt, đối chiếu những gì, và duyệt ở đâu?</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">4</span><div><p class="font-bold leading-snug text-heading">Dấu vết</p><p class="mt-1 text-sm text-muted">Nhật ký có cho biết thao tác nào đến từ AI không?</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">5</span><div><p class="font-bold leading-snug text-heading">Dữ liệu</p><p class="mt-1 text-sm text-muted">Dữ liệu tài chính đi đến đâu, qua dịch vụ nào, ai được phép gửi?</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">6</span><div><p class="font-bold leading-snug text-heading">Sự cố</p><p class="mt-1 text-sm text-muted">Khi sai, ai thu hồi mã kết nối, ai rà soát và xử lý?</p></div></li></ol>
<figcaption class="mt-2 text-center text-sm italic text-muted">Hình 4. Sáu câu cần trả lời trước khi cho phép.</figcaption>
</figure>

Nếu chưa trả lời được, nhân viên nào muốn làm nhanh hơn cũng có thể tự đặt ra quy tắc của mình.

## Công ty đã có quy định chưa? Và cho nghỉ việc có hợp lý không?

Câu thứ hai phụ thuộc nhiều vào câu thứ nhất. Một công ty chưa nói gì về AI, nhưng cho nghỉ người dùng AI, đang xử lý hậu quả của một khoảng trống mà chính mình để lại.

Không có quy định riêng về AI cũng chưa có nghĩa là mọi thứ đều được phép. Nội quy có thể đã cấm chia sẻ tài khoản, cấm đưa dữ liệu tài chính ra công cụ chưa được duyệt, hoặc yêu cầu bảo mật thông tin. Cần đọc lại xem hành vi cụ thể rơi vào đâu.

Video không nói "cho nghỉ" là hình thức nào: sa thải kỷ luật, thỏa thuận chấm dứt hay kết thúc thử việc. Mỗi hình thức có điều kiện khác nhau. Nếu là **sa thải kỷ luật** theo [Bộ luật Lao động](https://luatvietnam.vn/lao-dong/van-ban-hop-nhat-18-vbhn-vpqh-2026-hop-nhat-bo-luat-lao-dong-426612-d5.html), ít nhất cần trả lời:

<figure class="not-prose my-10" role="group" aria-label="Bốn câu trước khi kỷ luật: căn cứ, quy định có sẵn, lỗi và trình tự, mức độ">
<ol class="grid gap-3 sm:grid-cols-2"><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">1</span><div><p class="font-bold leading-snug text-heading">Căn cứ</p><p class="mt-1 text-sm text-muted">Hành vi có thuộc trường hợp sa thải tại Điều 125 không? Ví dụ: tiết lộ bí mật kinh doanh; hoặc gây thiệt hại nghiêm trọng, đe dọa gây thiệt hại đặc biệt nghiêm trọng, theo nội quy.</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">2</span><div><p class="font-bold leading-snug text-heading">Quy định có sẵn</p><p class="mt-1 text-sm text-muted">Điều 127 cấm xử lý kỷ luật với hành vi không có trong nội quy, hợp đồng hoặc pháp luật lao động.</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">3</span><div><p class="font-bold leading-snug text-heading">Lỗi và trình tự</p><p class="mt-1 text-sm text-muted">Điều 122: người sử dụng lao động phải chứng minh lỗi, đúng thủ tục; người lao động được bào chữa.</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">4</span><div><p class="font-bold leading-snug text-heading">Mức độ</p><p class="mt-1 text-sm text-muted">Đã có thiệt hại chưa, rủi ro lớn đến đâu, có được hướng dẫn không, có cố che giấu không?</p></div></li></ol>
<p class="mt-3 text-center text-xs text-muted">Phân tích từ góc độ quản trị, không phải tư vấn pháp lý.</p><figcaption class="mt-2 text-center text-sm italic text-muted">Hình 5. Bốn câu trước khi sa thải kỷ luật.</figcaption>
</figure>

Rủi ro trong câu chuyện này là thật. Nhưng "rủi ro cực lớn" chưa tự động thành căn cứ sa thải. Khi công ty còn đang rà soát bút toán, mức độ thiệt hại cũng chưa rõ. Luật có cơ chế tạm đình chỉ công việc cho những vụ việc phức tạp cần xác minh (Điều 128), và việc khóa quyền truy cập có thể làm ngay.

Một quy định AI cho phòng kế toán không cần dài. Nó nên trả lời: công cụ nào được dùng; dữ liệu nào được đưa vào; AI được làm đến mức nào; có được dùng tài khoản cá nhân không (nên là không); ai duyệt; phát hiện sai thì báo ai; vi phạm thì xử lý ra sao. Phần gắn với kỷ luật cần được đưa vào nội quy lao động đúng thủ tục và phổ biến cho nhân viên. Một email nhắc nhở là chưa đủ chắc.

*Luật số 52/2026/QH16 sửa một số điều của Bộ luật Lao động, hiệu lực từ 01/3/2027. Hãy kiểm tra văn bản đang áp dụng và hỏi luật sư trước khi quyết định một trường hợp cụ thể.*

## Nếu chuyện đã xảy ra

- Ngắt phiên đăng nhập, đổi mật khẩu, thu hồi mã kết nối liên quan.
- Lưu lại nhật ký trước khi sửa bất cứ thứ gì.
- Lập danh sách chứng từ được thêm, sửa, xóa trong khoảng thời gian đó và đối chiếu với chứng từ gốc.
- Xác minh xong rồi mới quyết định trách nhiệm cá nhân.

Vấn đề không nằm ở chỗ kế toán có nên dùng AI. Vấn đề là doanh nghiệp đã quyết định **AI được làm đến đâu** trước khi ai đó tự quyết thay hay chưa.

---

**Doanh nghiệp bạn đã quy định AI được truy cập hệ thống nào, với quyền gì chưa?**

→ [Làm AI Readiness Assessment](/readiness/ai) để xác định mức độ sẵn sàng AI của doanh nghiệp bạn.

**Đọc thêm:**

- (pillar) [AI Readiness: tại sao AI không tự làm doanh nghiệp thông minh hơn](/insights/ai/ai-readiness-doanh-nghiep)
- (bài liên quan) [Mỗi AI Agent cần một hồ sơ quyền hạn](/insights/ai/ho-so-quyen-han-ai-agent)
- (bài liên quan) [AI Agent và Cybersecurity](/insights/ai/ai-agent-va-cybersecurity)

## Ghi chú nguồn

- Video TikTok do một người làm nghề kế toán đăng; nội dung theo bản chuyển lời nói thành văn bản. Lời kể một phía, chưa kiểm chứng.
- MISA, Open API AMIS Kế toán (developer.misa.vn, actdocs.misa.vn), truy cập 30/12/2026. Mới đọc một phần tài liệu và phần tóm lược; chưa gọi thử API.
- README của andyluu98/misa-mcp và HuuPhucGL/hp-mcp-misa trên GitHub. Chưa cài đặt, chưa đọc mã nguồn.
- MISA, trang hướng dẫn thiết lập quyền cho vai trò trên AMIS Kế toán (helpact.misa.vn).
- Điều 28 Thông tư 99/2025/TT-BTC, đọc qua bản tóm lược của LuatVietnam; chưa đối chiếu toàn văn.
- OWASP, LLM06:2025 Excessive Agency.
- Bộ luật Lao động, Văn bản hợp nhất 18/VBHN-VPQH (2026), Điều 122, 125, 127, 128; Luật số 52/2026/QH16. Đọc qua trích dẫn và tóm lược trên các trang pháp luật, chưa đối chiếu toàn văn.
- Phân tích từ góc độ quản trị, không phải tư vấn tuân thủ hay pháp lý.
